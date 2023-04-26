## Question Answering Pipeline

### README file 

### Component Overview 

**Description**: Pipeline component for question answering

**Version**: 0.0.5

**Type**: pipeline

### YAML Syntax 

## Inputs 

Compute parameters

| Name                            | Description                                                                                                                       | Type    | Default | Optional | Enum |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ------- | ------- | -------- | ---- |
| compute_model_import            | compute to be used for model_import eg. provide 'FT-Cluster' if your compute is named 'FT-Cluster'                                | string  |         | False    |      |
| compute_preprocess              | compute to be used for preprocess eg. provide 'FT-Cluster' if your compute is named 'FT-Cluster'                                  | string  |         | False    |      |
| compute_finetune                | compute to be used for finetune eg. provide 'FT-Cluster' if your compute is named 'FT-Cluster'                                    | string  |         | False    |      |
| compute_model_evaluation        | compute to be used for finetune eg. provide 'FT-Cluster' if your compute is named 'FT-Cluster'                                    | string  |         | False    |      |
| num_nodes_finetune              | number of nodes to be used for finetuning (used for distributed training)                                                         | integer | 1       | True     |      |
| number_of_gpu_to_use_finetuning | number of gpus to be used per node for finetuning, should be equal to number of gpu per node in the compute SKU used for finetune | integer | 1       | True     |      |

ModelSelector parameters

| Name           | Description                                                                                                                                                                                                                                                           | Type   | Default | Optional | Enum |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------ | ------- | -------- | ---- |
| huggingface_id | Input HuggingFace model id. Incase of continual finetuning provide proper id. Models from Hugging Face are subject to third party license terms available on the Hugging Face model details page. It is your responsibility to comply with the model's license terms. | string |         | True     |      |

Continual-Finetuning model path

| Name               | Description                                                                                                    | Type         | Default | Optional | Enum |
| ------------------ | -------------------------------------------------------------------------------------------------------------- | ------------ | ------- | -------- | ---- |
| pytorch_model_path | Input folder path containing pytorch model for further finetuning. Proper model/huggingface id must be passed. | custom_model |         | True     |      |
| mlflow_model_path  | Input folder path containing mlflow model for further finetuning. Proper model/huggingface id must be passed.  | mlflow_model |         | True     |      |

Preprocessing parameters

| Name                        | Description                                                                                                                                   | Type    | Default | Optional | Enum |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | ------- | ------- | -------- | ---- |
| question_key                | The question whose answer needs to be extracted from the provided context                                                                     | string  |         | False    |      |
| context_key                 | The context that contains the answer to the question                                                                                          | string  |         | False    |      |
| answers_key                 | The value of this field is text in JSON format with two nested keys: answer_start_key and answer_text_key with their corresponding values     | string  |         | False    |      |
| answer_start_key            | Refers to the position where the answer beings in context. Needs a value that maps to a nested key in the values of the answers_key parameter | string  |         | False    |      |
| answer_text_key             | Contains the answer to the question. Needs a value that maps to a nested key in the values of the answers_key parameter                       | string  |         | False    |      |
| doc_stride                  | Number of ovelapping context tokens to use while splitting the examples into multiple splits based on the model sequence length               | integer | 128     | True     |      |
| n_best_size                 | Topk results to use for the predicted start and end token positions                                                                           | integer | 20      | True     |      |
| max_answer_length_in_tokens | Maximum answer length to consider                                                                                                             | integer | 30      | True     |      |
| batch_size                  | Number of examples to batch before calling the tokenization function                                                                          | integer | 1000    | True     |      |

Dataset path Parameters

| Name                    | Description                       | Type     | Default | Optional | Enum |
| ----------------------- | --------------------------------- | -------- | ------- | -------- | ---- |
| train_file_path         | Enter the train file path         | uri_file |         | True     |      |
| validation_file_path    | Enter the validation file path    | uri_file |         | True     |      |
| test_file_path          | Enter the test file path          | uri_file |         | True     |      |
| train_mltable_path      | Enter the train mltable path      | mltable  |         | True     |      |
| validation_mltable_path | Enter the validation mltable path | mltable  |         | True     |      |
| test_mltable_path       | Enter the test mltable path       | mltable  |         | True     |      |

Finetuning parameters Lora parameters

| Name               | Description                                                                         | Type    | Default | Optional | Enum              |
| ------------------ | ----------------------------------------------------------------------------------- | ------- | ------- | -------- | ----------------- |
| apply_lora         | lora enabled                                                                        | string  | false   | True     | ['true', 'false'] |
| merge_lora_weights | if set to true, the lora trained weights will be merged to base model before saving | string  | true    | True     | ['true', 'false'] |
| lora_alpha         | lora attention alpha                                                                | integer | 128     | True     |                   |
| lora_r             | lora dimension                                                                      | integer | 8       | True     |                   |
| lora_dropout       | lora dropout value                                                                  | number  | 0.0     | True     |                   |

Training parameters

| Name                        | Description                                                                                                                                                                                                                                                                        | Type    | Default  | Optional | Enum                                                                                           |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- | -------- | -------- | ---------------------------------------------------------------------------------------------- |
| num_train_epochs            | training epochs                                                                                                                                                                                                                                                                    | integer | 1        | True     |                                                                                                |
| max_steps                   | If set to a positive number, the total number of training steps to perform. Overrides 'epochs'. In case of using a finite iterable dataset the training may stop before reaching the set number of steps when all data is exhausted.                                               | integer | -1       | True     |                                                                                                |
| per_device_train_batch_size | Train batch size                                                                                                                                                                                                                                                                   | integer | 1        | True     |                                                                                                |
| per_device_eval_batch_size  | Validation batch size                                                                                                                                                                                                                                                              | integer | 1        | True     |                                                                                                |
| auto_find_batch_size        | Flag to enable auto finding of batch size. If the provided 'per_device_train_batch_size' goes into Out Of Memory (OOM) enabling auto_find_batch_size will find the correct batch size by iteratively reducing 'per_device_train_batch_size' by a factor of 2 till the OOM is fixed | string  | false    | True     | ['true', 'false']                                                                              |
| optim                       | Optimizer to be used while training                                                                                                                                                                                                                                                | string  | adamw_hf | True     | ['adamw_hf', 'adamw_torch', 'adafactor']                                                       |
| learning_rate               | Start learning rate. Defaults to linear scheduler.                                                                                                                                                                                                                                 | number  | 2e-05    | True     |                                                                                                |
| warmup_steps                | Number of steps used for a linear warmup from 0 to learning_rate                                                                                                                                                                                                                   | integer | 0        | True     |                                                                                                |
| weight_decay                | The weight decay to apply (if not zero) to all layers except all bias and LayerNorm weights in AdamW optimizer                                                                                                                                                                     | number  | 0.0      | True     |                                                                                                |
| adam_beta1                  | The beta1 hyperparameter for the AdamW optimizer                                                                                                                                                                                                                                   | number  | 0.9      | True     |                                                                                                |
| adam_beta2                  | The beta2 hyperparameter for the AdamW optimizer                                                                                                                                                                                                                                   | number  | 0.999    | True     |                                                                                                |
| adam_epsilon                | The epsilon hyperparameter for the AdamW optimizer                                                                                                                                                                                                                                 | number  | 1e-08    | True     |                                                                                                |
| gradient_accumulation_steps | Number of updates steps to accumulate the gradients for, before performing a backward/update pass                                                                                                                                                                                  | integer | 1        | True     |                                                                                                |
| lr_scheduler_type           | The scheduler type to use                                                                                                                                                                                                                                                          | string  | linear   | True     | ['linear', 'cosine', 'cosine_with_restarts', 'polynomial', 'constant', 'constant_with_warmup'] |
| precision                   | Apply mixed precision training. This can reduce memory footprint by performing operations in half-precision.                                                                                                                                                                       | string  | 32       | True     | ['32', '16']                                                                                   |
| seed                        | Random seed that will be set at the beginning of training                                                                                                                                                                                                                          | integer | 42       | True     |                                                                                                |
| enable_full_determinism     | Ensure reproducible behavior during distributed training                                                                                                                                                                                                                           | string  | false    | True     | ['true', 'false']                                                                              |
| dataloader_num_workers      | Number of subprocesses to use for data loading. 0 means that the data will be loaded in the main process.                                                                                                                                                                          | integer | 0        | True     |                                                                                                |
| ignore_mismatched_sizes     | Whether or not to raise an error if some of the weights from the checkpoint do not have the same size as the weights of the model                                                                                                                                                  | string  | true     | True     | ['true', 'false']                                                                              |
| max_grad_norm               | Maximum gradient norm (for gradient clipping)                                                                                                                                                                                                                                      | number  | 1.0      | True     |                                                                                                |
| evaluation_strategy         | The evaluation strategy to adopt during training                                                                                                                                                                                                                                   | string  | epoch    | True     | ['epoch', 'steps']                                                                             |
| evaluation_steps_interval   | The evaluation steps in fraction of an epoch steps to adopt during training. Overwrites evaluation_steps if not 0.                                                                                                                                                                 | number  | 0.0      | True     |                                                                                                |
| eval_steps                  | Number of update steps between two evals if evaluation_strategy='steps'                                                                                                                                                                                                            | integer | 500      | True     |                                                                                                |
| logging_strategy            | The logging strategy to adopt during training.                                                                                                                                                                                                                                     | string  | epoch    | True     | ['epoch', 'steps']                                                                             |
| logging_steps               | Number of update steps between two logs if logging_strategy='steps'                                                                                                                                                                                                                | integer | 500      | True     |                                                                                                |
| metric_for_best_model       | Specify the metric to use to compare two different models                                                                                                                                                                                                                          | string  | loss     | True     | ['loss', 'f1', 'exact']                                                                        |
| resume_from_checkpoint      | Loads Optimizer, Scheduler and Trainer state for finetuning if true                                                                                                                                                                                                                | string  | false    | True     | ['true', 'false']                                                                              |
| save_total_limit            | If a value is passed, will limit the total amount of checkpoints. Deletes the older checkpoints in output_dir. If the value is -1 saves all checkpoints"                                                                                                                           | integer | -1       | True     |                                                                                                |

Early Stopping Parameters

| Name                     | Description                                                                                  | Type    | Default | Optional | Enum              |
| ------------------------ | -------------------------------------------------------------------------------------------- | ------- | ------- | -------- | ----------------- |
| apply_early_stopping     | Enable early stopping                                                                        | string  | false   | True     | ['true', 'false'] |
| early_stopping_patience  | Stop training when the specified metric worsens for early_stopping_patience evaluation calls | integer | 1       | True     |                   |
| early_stopping_threshold | Denotes how much the specified metric must improve to satisfy early stopping conditions      | number  | 0.0     | True     |                   |

Deepspeed Parameters

| Name            | Description                                        | Type     | Default | Optional | Enum              |
| --------------- | -------------------------------------------------- | -------- | ------- | -------- | ----------------- |
| apply_deepspeed | If set to true, will enable deepspeed for training | string   | false   | True     | ['true', 'false'] |
| deepspeed       | Deepspeed config to be used for finetuning         | uri_file |         | True     |                   |

ORT Parameters

| Name      | Description                                       | Type   | Default | Optional | Enum              |
| --------- | ------------------------------------------------- | ------ | ------- | -------- | ----------------- |
| apply_ort | If set to true, will use the ONNXRunTime training | string | false   | True     | ['true', 'false'] |

MLFlow Parameters

| Name                 | Description                                                      | Type   | Default | Optional | Enum              |
| -------------------- | ---------------------------------------------------------------- | ------ | ------- | -------- | ----------------- |
| save_as_mlflow_model | If set to true, will save as mlflow model with pyfunc as flavour | string | true    | True     | ['true', 'false'] |

Model Evaluation parameters

| Name                     | Description                                     | Type     | Default | Optional | Enum |
| ------------------------ | ----------------------------------------------- | -------- | ------- | -------- | ---- |
| evaluation_config        | Additional parameters for Computing Metrics     | uri_file |         | True     |      |
| evaluation_config_params | Additional parameters as JSON serielized string | string   |         | True     |      |

## Outputs 

| Name                 | Description                                              | Type         |
| -------------------- | -------------------------------------------------------- | ------------ |
| pytorch_model_folder | Output dir to save the finetune model and other metadata | uri_folder   |
| mlflow_model_folder  | Output dir to save the finetune model as mlflow model    | mlflow_model |
| evaluation_result    | Test Data Evaluation Results                             | uri_folder   |

### Parameters 

### Code

### Environment 



### Compute Specifications 

