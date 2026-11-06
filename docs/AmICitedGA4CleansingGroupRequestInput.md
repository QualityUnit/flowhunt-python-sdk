# AmICitedGA4CleansingGroupRequestInput

A recursively nested group using the existing segment combinators.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**combinator** | [**SegmentRuleCombinator**](SegmentRuleCombinator.md) |  | [optional] 
**predicates** | [**List[AmICitedGA4CleansingGroupRequestInputPredicatesInner]**](AmICitedGA4CleansingGroupRequestInputPredicatesInner.md) |  | 
**value_rule** | [**AmICitedGA4ConversionValueRuleRequest**](AmICitedGA4ConversionValueRuleRequest.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_ga4_cleansing_group_request_input import AmICitedGA4CleansingGroupRequestInput

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedGA4CleansingGroupRequestInput from a JSON string
am_i_cited_ga4_cleansing_group_request_input_instance = AmICitedGA4CleansingGroupRequestInput.from_json(json)
# print the JSON string representation of the object
print(AmICitedGA4CleansingGroupRequestInput.to_json())

# convert the object into a dict
am_i_cited_ga4_cleansing_group_request_input_dict = am_i_cited_ga4_cleansing_group_request_input_instance.to_dict()
# create an instance of AmICitedGA4CleansingGroupRequestInput from a dict
am_i_cited_ga4_cleansing_group_request_input_from_dict = AmICitedGA4CleansingGroupRequestInput.from_dict(am_i_cited_ga4_cleansing_group_request_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


