## Add Error Analysis to RAI Insights Dashboard

### README file 

### Component Overview 

**Description**: Add Error Analysis to RAI Insights Dashboard [Learn More](https://aka.ms/RAIComponents)

**Version**: 0.6.0

**Type**: command

### YAML Syntax 

## Inputs 

| Name                   | Description | Type    | Default | Optional | Enum |
| ---------------------- | ----------- | ------- | ------- | -------- | ---- |
| rai_insights_dashboard |             | path    |         |          |      |
| max_depth              |             | integer | 3       |          |      |
| num_leaves             |             | integer | 31      |          |      |
| min_child_samples      |             | integer | 20      |          |      |
| filter_features        |             | string  | null    |          |      |

## Outputs 

| Name           | Description | Type |
| -------------- | ----------- | ---- |
| error_analysis |             | path |

### Parameters 

### Code

../src/

### Environment 

azureml://registries/azureml/environments/responsibleai-ubuntu20.04-py38-cpu/versions/10

### Compute Specifications 

