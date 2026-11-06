# AmICitedEshopSegmentGroupRequestPredicatesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**combinator** | [**SegmentRuleCombinator**](SegmentRuleCombinator.md) |  | [optional] 
**predicates** | [**List[AmICitedEshopSegmentGroupRequestPredicatesInner]**](AmICitedEshopSegmentGroupRequestPredicatesInner.md) | At least one condition: an empty group would select the entire customer base under a name that promises otherwise. | 
**var_field** | **str** | A column of the customer segment mart. Validated against the mart&#39;s own column list -- anything else is rejected, never ignored, because a dropped condition silently widens the segment. | 
**operator** | [**SegmentRuleOperator**](SegmentRuleOperator.md) |  | 
**value** | [**Value1**](Value1.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_eshop_segment_group_request_predicates_inner import AmICitedEshopSegmentGroupRequestPredicatesInner

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopSegmentGroupRequestPredicatesInner from a JSON string
am_i_cited_eshop_segment_group_request_predicates_inner_instance = AmICitedEshopSegmentGroupRequestPredicatesInner.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopSegmentGroupRequestPredicatesInner.to_json())

# convert the object into a dict
am_i_cited_eshop_segment_group_request_predicates_inner_dict = am_i_cited_eshop_segment_group_request_predicates_inner_instance.to_dict()
# create an instance of AmICitedEshopSegmentGroupRequestPredicatesInner from a dict
am_i_cited_eshop_segment_group_request_predicates_inner_from_dict = AmICitedEshopSegmentGroupRequestPredicatesInner.from_dict(am_i_cited_eshop_segment_group_request_predicates_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


