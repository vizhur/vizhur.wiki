## RAI Vision Insights

### README file 

### Component Overview 

**Version**: 0.0.2.preview

**Type**: command

### YAML Syntax 

## Inputs 

| Name                                  | Description | Type         | Default        | Optional | Enum                                                                          |
| ------------------------------------- | ----------- | ------------ | -------------- | -------- | ----------------------------------------------------------------------------- |
| task_type                             |             | string       |                |          | ['image_classification', 'multilabel_image_classification']                   |
| model_input                           |             | mlflow_model |                | False    |                                                                               |
| model_info                            |             | string       |                | False    |                                                                               |
| train_dataset                         |             | mltable      |                |          |                                                                               |
| test_dataset                          |             | mltable      |                |          |                                                                               |
| target_column_name                    |             | string       |                |          |                                                                               |
| maximum_rows_for_test_dataset         |             | integer      | 5000           |          |                                                                               |
| classes                               |             | string       | []             |          |                                                                               |
| precompute_explanation                |             | boolean      | True           |          |                                                                               |
| use_model_dependency                  |             | boolean      | False          |          |                                                                               |
| model_type                            |             | string       |                |          | ['pyfunc', 'fastai']                                                          |
| xai_algorithm                         |             | string       | guided_gradcam | True     | ['guided_backprop', 'guided_gradcam', 'integrated_gradients', 'xrai', 'shap'] |
| n_steps                               |             | integer      |                | True     |                                                                               |
| xrai_fast                             |             | boolean      |                | True     |                                                                               |
| approximation_method                  |             | string       |                | True     | ['gausslegendre', 'riemann_middle']                                           |
| confidence_score_threshold_multilabel |             | number       |                | True     |                                                                               |
| dataset_type                          |             | string       | public         |          | ['private', 'public']                                                         |

## Outputs 

| Name      | Description | Type |
| --------- | ----------- | ---- |
| dashboard |             | path |
| ux_json   |             | path |

### Parameters 

### Code

../src

### Environment 

azureml://registries/azureml/environments/responsibleai-vision-ubuntu20.04-py38-cpu/versions/10

### Compute Specifications 

