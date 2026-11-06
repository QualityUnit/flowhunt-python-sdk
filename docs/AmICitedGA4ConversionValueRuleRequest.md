# AmICitedGA4ConversionValueRuleRequest

Select event revenue or a fixed normalized value for one conversion.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**mode** | **str** |  | 
**fixed_value_micros** | **int** |  | [optional] 
**fixed_currency** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_ga4_conversion_value_rule_request import AmICitedGA4ConversionValueRuleRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedGA4ConversionValueRuleRequest from a JSON string
am_i_cited_ga4_conversion_value_rule_request_instance = AmICitedGA4ConversionValueRuleRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedGA4ConversionValueRuleRequest.to_json())

# convert the object into a dict
am_i_cited_ga4_conversion_value_rule_request_dict = am_i_cited_ga4_conversion_value_rule_request_instance.to_dict()
# create an instance of AmICitedGA4ConversionValueRuleRequest from a dict
am_i_cited_ga4_conversion_value_rule_request_from_dict = AmICitedGA4ConversionValueRuleRequest.from_dict(am_i_cited_ga4_conversion_value_rule_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


