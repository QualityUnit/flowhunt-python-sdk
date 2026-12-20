# FlowCreditUsage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cost** | **int** |  | 
**component_name** | **str** |  | 
**completion_tokens** | **int** |  | [optional] [default to 0]
**prompt_tokens** | **int** |  | [optional] [default to 0]
**model_name** | **str** |  | [optional] [default to '']
**operation_date** | **datetime** |  | 
**total_tokens** | **int** |  | [optional] [default to 0]
**component_id** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.flow_credit_usage import FlowCreditUsage

# TODO update the JSON string below
json = "{}"
# create an instance of FlowCreditUsage from a JSON string
flow_credit_usage_instance = FlowCreditUsage.from_json(json)
# print the JSON string representation of the object
print(FlowCreditUsage.to_json())

# convert the object into a dict
flow_credit_usage_dict = flow_credit_usage_instance.to_dict()
# create an instance of FlowCreditUsage from a dict
flow_credit_usage_from_dict = FlowCreditUsage.from_dict(flow_credit_usage_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


