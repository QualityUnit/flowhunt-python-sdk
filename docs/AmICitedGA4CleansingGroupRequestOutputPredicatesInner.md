# AmICitedGA4CleansingGroupRequestOutputPredicatesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**combinator** | [**SegmentRuleCombinator**](SegmentRuleCombinator.md) |  | [optional] 
**predicates** | [**List[AmICitedGA4CleansingGroupRequestOutputPredicatesInner]**](AmICitedGA4CleansingGroupRequestOutputPredicatesInner.md) |  | 
**value_rule** | [**AmICitedGA4ConversionValueRuleRequest**](AmICitedGA4ConversionValueRuleRequest.md) |  | [optional] 
**var_field** | **str** |  | 
**operator** | [**SegmentRuleOperator**](SegmentRuleOperator.md) |  | 
**value** | [**Value2**](Value2.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_ga4_cleansing_group_request_output_predicates_inner import AmICitedGA4CleansingGroupRequestOutputPredicatesInner

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedGA4CleansingGroupRequestOutputPredicatesInner from a JSON string
am_i_cited_ga4_cleansing_group_request_output_predicates_inner_instance = AmICitedGA4CleansingGroupRequestOutputPredicatesInner.from_json(json)
# print the JSON string representation of the object
print(AmICitedGA4CleansingGroupRequestOutputPredicatesInner.to_json())

# convert the object into a dict
am_i_cited_ga4_cleansing_group_request_output_predicates_inner_dict = am_i_cited_ga4_cleansing_group_request_output_predicates_inner_instance.to_dict()
# create an instance of AmICitedGA4CleansingGroupRequestOutputPredicatesInner from a dict
am_i_cited_ga4_cleansing_group_request_output_predicates_inner_from_dict = AmICitedGA4CleansingGroupRequestOutputPredicatesInner.from_dict(am_i_cited_ga4_cleansing_group_request_output_predicates_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


