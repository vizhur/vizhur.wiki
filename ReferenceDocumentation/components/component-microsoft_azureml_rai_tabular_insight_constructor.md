## RAI Insights Dashboard Constructor

### README file 

### Component Overview 

**Description**: RAI Insights Dashboard Constructor [Learn More](https://aka.ms/RAIComponents)

**Version**: 0.6.0

**Type**: command

### YAML Syntax 

## Inputs 

| Name            | Description | Type         | Default | Optional | Enum                             |
| --------------- | ----------- | ------------ | ------- | -------- | -------------------------------- |
| title           |             | string       |         |          |                                  |
| task_type       |             | string       |         |          | ['classification', 'regression'] |
| model_info_path |             | path         |         | True     |                                  |
| model_input     |             | mlflow_model |         | True     |                                  |
| model_info      |             | string       |         | True     |                                  |
| train_dataset   |             | path         |         |          |                                  |

Parquet, or MLTable

| Name         | Description | Type | Default | Optional | Enum |
| ------------ | ----------- | ---- | ------- | -------- | ---- |
| test_dataset |             | path |         |          |      |

Parquet, or MLTable

| Name                          | Description | Type    | Default | Optional | Enum |
| ----------------------------- | ----------- | ------- | ------- | -------- | ---- |
| target_column_name            |             | string  |         |          |      |
| maximum_rows_for_test_dataset |             | integer | 5000    |          |      |
| categorical_column_names      |             | string  | []      |          |      |
| classes                       |             | string  | []      |          |      |
| feature_metadata              |             | string  | {}      |          |      |
| use_model_dependency          |             | boolean | False   |          |      |

## Outputs 

| Name                   | Description | Type |
| ---------------------- | ----------- | ---- |
| rai_insights_dashboard |             | path |

### Parameters 

### Code

../src/

### Environment 

azureml://registries/azureml/environments/responsibleai-ubuntu20.04-py38-cpu/versions/10

### Compute Specifications 

