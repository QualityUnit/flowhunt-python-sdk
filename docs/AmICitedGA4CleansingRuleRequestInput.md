# AmICitedGA4CleansingRuleRequestInput

One stable, named rule in a cleansing category.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rule_id** | **str** |  | 
**name** | **str** |  | 
**rule** | [**AmICitedGA4CleansingGroupRequestInput**](AmICitedGA4CleansingGroupRequestInput.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_ga4_cleansing_rule_request_input import AmICitedGA4CleansingRuleRequestInput

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedGA4CleansingRuleRequestInput from a JSON string
am_i_cited_ga4_cleansing_rule_request_input_instance = AmICitedGA4CleansingRuleRequestInput.from_json(json)
# print the JSON string representation of the object
print(AmICitedGA4CleansingRuleRequestInput.to_json())

# convert the object into a dict
am_i_cited_ga4_cleansing_rule_request_input_dict = am_i_cited_ga4_cleansing_rule_request_input_instance.to_dict()
# create an instance of AmICitedGA4CleansingRuleRequestInput from a dict
am_i_cited_ga4_cleansing_rule_request_input_from_dict = AmICitedGA4CleansingRuleRequestInput.from_dict(am_i_cited_ga4_cleansing_rule_request_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


