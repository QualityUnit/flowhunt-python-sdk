# AmICitedGA4CleansingRulesReplaceRequest

The complete desired configuration; omitted categories become empty.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**event_name_mapping** | [**List[AmICitedGA4CleansingRuleRequestInput]**](AmICitedGA4CleansingRuleRequestInput.md) |  | [optional] 
**conversion_events** | [**List[AmICitedGA4CleansingRuleRequestInput]**](AmICitedGA4CleansingRuleRequestInput.md) |  | [optional] 
**internal_traffic** | [**List[AmICitedGA4CleansingRuleRequestInput]**](AmICitedGA4CleansingRuleRequestInput.md) |  | [optional] 
**test_traffic** | [**List[AmICitedGA4CleansingRuleRequestInput]**](AmICitedGA4CleansingRuleRequestInput.md) |  | [optional] 
**channel_mapping** | [**List[AmICitedGA4CleansingRuleRequestInput]**](AmICitedGA4CleansingRuleRequestInput.md) |  | [optional] 
**technical_referrers** | [**List[AmICitedGA4CleansingRuleRequestInput]**](AmICitedGA4CleansingRuleRequestInput.md) |  | [optional] 
**ai_assistant_hosts** | [**List[AmICitedGA4CleansingRuleRequestInput]**](AmICitedGA4CleansingRuleRequestInput.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_ga4_cleansing_rules_replace_request import AmICitedGA4CleansingRulesReplaceRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedGA4CleansingRulesReplaceRequest from a JSON string
am_i_cited_ga4_cleansing_rules_replace_request_instance = AmICitedGA4CleansingRulesReplaceRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedGA4CleansingRulesReplaceRequest.to_json())

# convert the object into a dict
am_i_cited_ga4_cleansing_rules_replace_request_dict = am_i_cited_ga4_cleansing_rules_replace_request_instance.to_dict()
# create an instance of AmICitedGA4CleansingRulesReplaceRequest from a dict
am_i_cited_ga4_cleansing_rules_replace_request_from_dict = AmICitedGA4CleansingRulesReplaceRequest.from_dict(am_i_cited_ga4_cleansing_rules_replace_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


