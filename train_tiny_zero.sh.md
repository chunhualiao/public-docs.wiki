[[TinyZero]]>

explain the command below in details, including what each option does:

The script scripts/train_tiny_zero.sh is used to train a model using the [[PPO]] (Proximal Policy Optimization) algorithm. It executes the verl.trainer.main_ppo

```
python3 -m verl.trainer.main_ppo \
data.train_files=$DATA_DIR/train.parquet \
data.val_files=$DATA_DIR/test.parquet \
data.train_batch_size=256 \
data.val_batch_size=1312 \
data.max_prompt_length=256 \
data.max_response_length=1024 \
actor_rollout_ref.model.path=$BASE_MODEL \
actor_rollout_ref.actor.optim.lr=1e-6 \
actor_rollout_ref.actor.ppo_mini_batch_size=128 \
actor_rollout_ref.actor.ppo_micro_batch_size=8 \
actor_rollout_ref.rollout.log_prob_micro_batch_size=8 \
actor_rollout_ref.rollout.tensor_model_parallel_size=$ROLLOUT_TP_SIZE \
actor_rollout_ref.rollout.gpu_memory_utilization=0.4 \
actor_rollout_ref.ref.log_prob_micro_batch_size=4 \
critic.optim.lr=1e-5 \
critic.model.path=$BASE_MODEL \
critic.ppo_micro_batch_size=8 \
algorithm.kl_ctrl.kl_coef=0.001 \
trainer.logger=['wandb'] \
trainer.val_before_train=False \
trainer.default_hdfs_dir=null \
trainer.n_gpus_per_node=$N_GPUS \
trainer.nnodes=1 \
trainer.save_freq=100 \
trainer.test_freq=100 \
trainer.project_name=TinyZero \
trainer.experiment_name=$EXPERIMENT_NAME \
trainer.total_epochs=15 2>&1 | tee verl_demo.log
```

Here's a detailed breakdown of the command and its components:

---

### **Base Command**
```bash
python3 -m verl.trainer.main_ppo
```
- **Purpose**: Runs the Proximal Policy Optimization (PPO) training script from the `verl` library.
- **`-m`**: Executes the specified module (`verl.trainer.main_ppo`) as a script.

---

### **Data Configuration**
| Parameter | Value | Description |
|-----------|-------|-------------|
| `data.train_files` | `$DATA_DIR/train.parquet` | Path to training data (Parquet format). |
| `data.val_files` | `$DATA_DIR/test.parquet` | Path to validation/evaluation data. |
| `data.train_batch_size` | `256` | Batch size for training. |
| `data.val_batch_size` | `1312` | Batch size for validation. |
| `data.max_prompt_length` | `256` | Truncate prompts to this token length. |
| `data.max_response_length` | `1024` | Truncate responses to this token length. |

---

### **Actor/Rollout Configuration**
| Parameter | Value | Description |
|-----------|-------|-------------|
| `actor_rollout_ref.model.path` | `$BASE_MODEL` | Path to the base model (e.g., HuggingFace model) used for the actor. |
| `actor_rollout_ref.actor.optim.lr` | `1e-6` | Learning rate for the actor’s optimizer. |
| `actor_rollout_ref.actor.ppo_mini_batch_size` | `128` | Mini-batch size for PPO updates. |
| `actor_rollout_ref.actor.ppo_micro_batch_size` | `8` | Micro-batch size for gradient accumulation. |
| `actor_rollout_ref.rollout.log_prob_micro_batch_size` | `8` | Batch size for computing log probabilities during rollouts. |
| `actor_rollout_ref.rollout.tensor_model_parallel_size` | `$ROLLOUT_TP_SIZE` | Tensor parallelism degree for distributed inference. |
| `actor_rollout_ref.rollout.gpu_memory_utilization` | `0.4` | Fraction of GPU memory reserved for rollouts (prevents OOM). |
| `actor_rollout_ref.ref.log_prob_micro_batch_size` | `4` | Batch size for reference model log probability calculations. |

---

### **Critic Configuration**
| Parameter | Value | Description |
|-----------|-------|-------------|
| `critic.optim.lr` | `1e-5` | Learning rate for the critic’s optimizer. |
| `critic.model.path` | `$BASE_MODEL` | Base model for the critic (often same as actor). |
| `critic.ppo_micro_batch_size` | `8` | Micro-batch size for critic updates. |

---

### **Algorithm Configuration**
| Parameter | Value | Description |
|-----------|-------|-------------|
| `algorithm.kl_ctrl.kl_coef` | `0.001` | Coefficient for KL divergence penalty (controls deviation from the reference policy). |

---

### **Training Infrastructure & Logging**
| Parameter | Value | Description |
|-----------|-------|-------------|
| `trainer.logger` | `['wandb']` | Log metrics to Weights & Biases (W&B). |
| `trainer.val_before_train` | `False` | Skip validation before starting training. |
| `trainer.default_hdfs_dir` | `null` | Disable HDFS storage (using local/NERSC storage). |
| `trainer.n_gpus_per_node` | `$N_GPUS` | Number of GPUs per node (e.g., `4` on Perlmutter). |
| `trainer.nnodes` | `1` | Number of nodes (1 node = 4 A100 GPUs on Perlmutter). |
| `trainer.save_freq` | `100` | Save checkpoint every 100 steps. |
| `trainer.test_freq` | `100` | Run validation every 100 steps. |
| `trainer.project_name` | `TinyZero` | W&B project name. |
| `trainer.experiment_name` | `$EXPERIMENT_NAME` | Unique identifier for this run. |
| `trainer.total_epochs` | `15` | Total training epochs. |

---

### **Logging & Output**
```bash
2>&1 | tee verl_demo.log
```
- **`2>&1`**: Redirects `stderr` to `stdout`.
- **`tee verl_demo.log`**: Saves all output to `verl_demo.log` while printing to the terminal.

---

### **Key Concepts**
1. **PPO Workflow**:
   - **Actor**: Generates actions (responses) during rollouts.
   - **Critic**: Evaluates the value of states (responses).
   - **KL Control**: Penalizes large deviations from the reference policy to stabilize training.

2. **Batch Sizes**:
   - **Micro-batch**: Smaller batches for gradient accumulation (memory optimization).
   - **Mini-batch**: Subsets of the full batch for PPO updates.

3. **Distributed Training**:
   - `tensor_model_parallel_size`: Splits the model across GPUs (e.g., for large models).

4. **Checkpointing**:
   - `save_freq=100`: Frequent saves allow resuming from interruptions.

---

### **Example Workflow on Perlmutter**
```bash
# Set environment variables
export DATA_DIR=/global/cscratch1/sd/yourname/data
export BASE_MODEL=EleutherAI/pythia-1.4b
export ROLLOUT_TP_SIZE=2
export N_GPUS=4
export EXPERIMENT_NAME=run1

# Submit job
sbatch job_script.sh
```

For more details, refer to:
- [NERSC Perlmutter Documentation](https://docs.nersc.gov/systems/perlmutter/)
- [Weights & Biases Logging](https://wandb.ai)