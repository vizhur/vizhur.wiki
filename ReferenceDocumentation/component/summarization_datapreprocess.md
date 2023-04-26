## Summarization DataPreProcess

### README file 

### Component Overview 

**Description**: Component to preprocess data for summarization task

**Version**: 0.0.5

**Type**: command

### YAML Syntax 

## Inputs 

Summarization task arguments

| Name               | Description                                                                                                                  | Type    | Default | Optional | Enum |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------- | ------- | ------- | -------- | ---- |
| document_key       | Key for document in an example                                                                                               | string  |         | False    |      |
| summary_key        | Key for document summary in an example                                                                                       | string  |         | False    |      |
| summarization_lang | Language for document and summary key. Set this option only for mbart and t5 models. Refer to documentation for more details | string  |         | True     |      |
| batch_size         | Number of examples to batch before calling the tokenization function                                                         | integer | 1000    | True     |      |

Inputs

| Name                    | Description                       | Type     | Default | Optional | Enum |
| ----------------------- | --------------------------------- | -------- | ------- | -------- | ---- |
| train_file_path         | Enter the train file path         | uri_file |         | True     |      |
| validation_file_path    | Enter the validation file path    | uri_file |         | True     |      |
| test_file_path          | Enter the test file path          | uri_file |         | True     |      |
| train_mltable_path      | Enter the train mltable path      | mltable  |         | True     |      |
| validation_mltable_path | Enter the validation mltable path | mltable  |         | True     |      |
| test_mltable_path       | Enter the test mltable path       | mltable  |         | True     |      |

Dataset parameters

| Name                  | Description                                                                                          | Type       | Default | Optional | Enum |
| --------------------- | ---------------------------------------------------------------------------------------------------- | ---------- | ------- | -------- | ---- |
| model_selector_output | output folder of model selector containing model metadata like config, checkpoints, tokenizer config | uri_folder |         | False    |      |

## Outputs 

| Name       | Description                                        | Type       |
| ---------- | -------------------------------------------------- | ---------- |
| output_dir | folder to store preprocessed outputs of input data | uri_folder |

### Parameters 

### Code

../../../src/preprocess

### Environment 

azureml://registries/azureml/environments/acft-hf-nlp-gpu/versions/3

### Compute Specifications 

