# AmICitedEshopSegmentPredicateRequest

One comparison between a customer field and a value.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_field** | **str** | A column of the customer segment mart. Validated against the mart&#39;s own column list -- anything else is rejected, never ignored, because a dropped condition silently widens the segment. | 
**operator** | [**SegmentRuleOperator**](SegmentRuleOperator.md) |  | 
**value** | [**Value1**](Value1.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_eshop_segment_predicate_request import AmICitedEshopSegmentPredicateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopSegmentPredicateRequest from a JSON string
am_i_cited_eshop_segment_predicate_request_instance = AmICitedEshopSegmentPredicateRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopSegmentPredicateRequest.to_json())

# convert the object into a dict
am_i_cited_eshop_segment_predicate_request_dict = am_i_cited_eshop_segment_predicate_request_instance.to_dict()
# create an instance of AmICitedEshopSegmentPredicateRequest from a dict
am_i_cited_eshop_segment_predicate_request_from_dict = AmICitedEshopSegmentPredicateRequest.from_dict(am_i_cited_eshop_segment_predicate_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


