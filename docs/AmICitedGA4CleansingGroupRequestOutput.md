# AmICitedGA4CleansingGroupRequestOutput

A recursively nested group using the existing segment combinators.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**combinator** | [**SegmentRuleCombinator**](SegmentRuleCombinator.md) |  | [optional] 
**predicates** | [**List[AmICitedGA4CleansingGroupRequestOutputPredicatesInner]**](AmICitedGA4CleansingGroupRequestOutputPredicatesInner.md) |  | 
**value_rule** | [**AmICitedGA4ConversionValueRuleRequest**](AmICitedGA4ConversionValueRuleRequest.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_ga4_cleansing_group_request_output import AmICitedGA4CleansingGroupRequestOutput

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedGA4CleansingGroupRequestOutput from a JSON string
am_i_cited_ga4_cleansing_group_request_output_instance = AmICitedGA4CleansingGroupRequestOutput.from_json(json)
# print the JSON string representation of the object
print(AmICitedGA4CleansingGroupRequestOutput.to_json())

# convert the object into a dict
am_i_cited_ga4_cleansing_group_request_output_dict = am_i_cited_ga4_cleansing_group_request_output_instance.to_dict()
# create an instance of AmICitedGA4CleansingGroupRequestOutput from a dict
am_i_cited_ga4_cleansing_group_request_output_from_dict = AmICitedGA4CleansingGroupRequestOutput.from_dict(am_i_cited_ga4_cleansing_group_request_output_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


