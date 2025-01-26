perlmutter@nersc

[liaoch@nid200349:~/workspace-scratch/TinyZero


https://gist.github.com/chunhualiao/e901003664f01c69ba840670cf85a609


```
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