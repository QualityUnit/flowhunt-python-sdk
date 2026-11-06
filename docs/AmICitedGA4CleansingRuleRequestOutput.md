# AmICitedGA4CleansingRuleRequestOutput

One stable, named rule in a cleansing category.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rule_id** | **str** |  | 
**name** | **str** |  | 
**rule** | [**AmICitedGA4CleansingGroupRequestOutput**](AmICitedGA4CleansingGroupRequestOutput.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_ga4_cleansing_rule_request_output import AmICitedGA4CleansingRuleRequestOutput

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedGA4CleansingRuleRequestOutput from a JSON string
am_i_cited_ga4_cleansing_rule_request_output_instance = AmICitedGA4CleansingRuleRequestOutput.from_json(json)
# print the JSON string representation of the object
print(AmICitedGA4CleansingRuleRequestOutput.to_json())

# convert the object into a dict
am_i_cited_ga4_cleansing_rule_request_output_dict = am_i_cited_ga4_cleansing_rule_request_output_instance.to_dict()
# create an instance of AmICitedGA4CleansingRuleRequestOutput from a dict
am_i_cited_ga4_cleansing_rule_request_output_from_dict = AmICitedGA4CleansingRuleRequestOutput.from_dict(am_i_cited_ga4_cleansing_rule_request_output_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


