## Generate rai insight score card (Public preview)

### README file 

### Component Overview 

**Description**: Generate rai insight score card [Learn More](https://aka.ms/RAIComponents)

**Version**: 0.6.0

**Type**: command

### YAML Syntax 

## Inputs 

| Name                    | Description | Type | Default | Optional | Enum |
| ----------------------- | ----------- | ---- | ------- | -------- | ---- |
| dashboard               |             | path |         |          |      |
| pdf_generation_config   |             | path |         |          |      |
| predefined_cohorts_json |             | path |         | True     |      |

## Outputs 

| Name      | Description | Type |
| --------- | ----------- | ---- |
| scorecard |             | path |

### Parameters 

### Code

../src/

### Environment 

azureml://registries/azureml/environments/responsibleai-ubuntu20.04-py38-cpu/versions/10

### Compute Specifications 

