# AmICitedGA4CleansingRulesResponse

A complete rule set plus its current configuration generation metadata.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**generation_id** | **str** |  | [optional] 
**fingerprint** | **str** |  | [optional] 
**published_at** | **datetime** |  | [optional] 
**event_name_mapping** | [**List[AmICitedGA4CleansingRuleRequestOutput]**](AmICitedGA4CleansingRuleRequestOutput.md) |  | [optional] 
**conversion_events** | [**List[AmICitedGA4CleansingRuleRequestOutput]**](AmICitedGA4CleansingRuleRequestOutput.md) |  | [optional] 
**internal_traffic** | [**List[AmICitedGA4CleansingRuleRequestOutput]**](AmICitedGA4CleansingRuleRequestOutput.md) |  | [optional] 
**test_traffic** | [**List[AmICitedGA4CleansingRuleRequestOutput]**](AmICitedGA4CleansingRuleRequestOutput.md) |  | [optional] 
**channel_mapping** | [**List[AmICitedGA4CleansingRuleRequestOutput]**](AmICitedGA4CleansingRuleRequestOutput.md) |  | [optional] 
**technical_referrers** | [**List[AmICitedGA4CleansingRuleRequestOutput]**](AmICitedGA4CleansingRuleRequestOutput.md) |  | [optional] 
**ai_assistant_hosts** | [**List[AmICitedGA4CleansingRuleRequestOutput]**](AmICitedGA4CleansingRuleRequestOutput.md) |  | [optional] 
**available_fields** | **Dict[str, List[str]]** |  | [optional] 
**available_operators** | **List[str]** |  | [optional] 
**max_depth** | **int** |  | [optional] [default to 3]
**max_predicates** | **int** |  | [optional] [default to 50]

## Example

```python
from flowhunt.models.am_i_cited_ga4_cleansing_rules_response import AmICitedGA4CleansingRulesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedGA4CleansingRulesResponse from a JSON string
am_i_cited_ga4_cleansing_rules_response_instance = AmICitedGA4CleansingRulesResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedGA4CleansingRulesResponse.to_json())

# convert the object into a dict
am_i_cited_ga4_cleansing_rules_response_dict = am_i_cited_ga4_cleansing_rules_response_instance.to_dict()
# create an instance of AmICitedGA4CleansingRulesResponse from a dict
am_i_cited_ga4_cleansing_rules_response_from_dict = AmICitedGA4CleansingRulesResponse.from_dict(am_i_cited_ga4_cleansing_rules_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


