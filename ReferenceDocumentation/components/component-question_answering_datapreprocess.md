## Question Answering DataPreProcess

### README file 

### Component Overview 

**Description**: Component to preprocess data for question answering task

**Version**: 0.0.5

**Type**: command

### YAML Syntax 

## Inputs 

Task arguments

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

