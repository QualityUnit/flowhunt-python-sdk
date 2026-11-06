# MarketingVariableResponse

One merge tag the console offers, and what it resolves to.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**description** | **str** |  | 
**workspace_only** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.marketing_variable_response import MarketingVariableResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MarketingVariableResponse from a JSON string
marketing_variable_response_instance = MarketingVariableResponse.from_json(json)
# print the JSON string representation of the object
print(MarketingVariableResponse.to_json())

# convert the object into a dict
marketing_variable_response_dict = marketing_variable_response_instance.to_dict()
# create an instance of MarketingVariableResponse from a dict
marketing_variable_response_from_dict = MarketingVariableResponse.from_dict(marketing_variable_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


