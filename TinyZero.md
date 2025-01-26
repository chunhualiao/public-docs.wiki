Goals
* how does it work?
   * 4 hours limit: 4 GPU, log.txt check TODO if it finishes. where to find things?
* how to adapt it to solve my problems: code translation, code optimization, doc generation, etc?
* do not use conda. it disappeared after re-login!
   * use venv instead!!
perlmutter@nersc

[liaoch@nid200349:~/workspace-scratch/TinyZero


https://gist.github.com/chunhualiao/e901003664f01c69ba840670cf85a609


```
pip install -r requirements.txt

export WANDB_API_KEY=your_api_key  ## replace it with real one!!!


export N_GPUS=4
export BASE_MODEL=$PWD/models/Qwen2.5-3B-Instruct
export DATA_DIR=$PWD/my_dataset
export ROLLOUT_TP_SIZE=4
export EXPERIMENT_NAME=countdown-qwen2.5-3b-instruct-4gpu
export VLLM_ATTENTION_BACKEND=XFORMERS

bash ./scripts/train_tiny_zero.sh

```
* where is the model saved?
* test before and after RL-based training
* test submission to job management for full-scale training

## training

Initializes model parallel training with 4-way tensor slicing

Loads 327,680 training samples from my_dataset/train.parquet

Uses XFormers optimized attention kernels

Saves checkpoints to checkpoints/countdown-qwen2.5-3b-instruct-4gpu

Implements RL training with:
* PPO algorithm
* Reward modeling
* Experience rollout
* Policy updates


Key Components:
```
# From train_tiny_zero.sh implementation:
trainer = PPOTrainer(
    model=AutoModelForCausalLM.from_pretrained(BASE_MODEL),
    reward_model=RuleBasedReward(),
    tokenizer=AutoTokenizer.from_pretrained(BASE_MODEL),
    rollout_parallel_size=ROLLOUT_TP_SIZE,
    experiment_name=EXPERIMENT_NAME
)
trainer.train(data_dir=DATA_DIR)
```

Expected Output:
* Training logs with metrics (loss, reward scores)
* Regular model checkpoints
* WandB integration for experiment tracking
* Final model in checkpoints/[EXPERIMENT_NAME]/final_model


## Troubleshooting

(main_task pid=490163) /global/homes/l/liaoch/.local/perlmutter/pytorch1.13.1/lib/python3.11/site-packages/vllm/connections.py:8: RuntimeWarning: Failed to read commit hash:

(main_task pid=490163) No module named 'vllm._version'

```
# First uninstall existing vllm
pip uninstall -y vllm

# Install vllm 0.6.3 from GitHub with build isolation disabled
pip install git+https://github.com/vllm-project/vllm@v0.6.3 --no-build-isolation

# Verify installation
python -c "from vllm.version import __version__; print(__version__)"

```