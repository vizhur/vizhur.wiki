## Feature Attribution Drift - Compute Metrics

### README file 

### Component Overview 

**Description**: Feature attribution drift using model monitoring.

**Version**: 0.0.3

**Type**: command

### YAML Syntax 

## Inputs 

| Name            | Description | Type    | Default | Optional | Enum |
| --------------- | ----------- | ------- | ------- | -------- | ---- |
| baseline_data   |             | mltable |         |          |      |
| production_data |             | mltable |         |          |      |

## Outputs 

| Name                     | Description | Type    |
| ------------------------ | ----------- | ------- |
| feature_attribution_data |             | mltable |

### Parameters 

### Code

../src/

### Environment 

azureml://registries/azureml/environments/responsibleai-ubuntu20.04-py38-cpu/versions/10

### Compute Specifications 

