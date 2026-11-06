# AmICitedEshopSegmentGroupRequest

A group of conditions, combined with 'and' or 'or'.  A group's children may themselves be groups, which is what makes \"A and (B or C)\" expressible. How deep that may go is bounded server-side rather than here: a recursive Pydantic model has no depth to declare, and the bound has to hold for a stored rule as well as for a request.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**combinator** | [**SegmentRuleCombinator**](SegmentRuleCombinator.md) |  | [optional] 
**predicates** | [**List[AmICitedEshopSegmentGroupRequestPredicatesInner]**](AmICitedEshopSegmentGroupRequestPredicatesInner.md) | At least one condition: an empty group would select the entire customer base under a name that promises otherwise. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_segment_group_request import AmICitedEshopSegmentGroupRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopSegmentGroupRequest from a JSON string
am_i_cited_eshop_segment_group_request_instance = AmICitedEshopSegmentGroupRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopSegmentGroupRequest.to_json())

# convert the object into a dict
am_i_cited_eshop_segment_group_request_dict = am_i_cited_eshop_segment_group_request_instance.to_dict()
# create an instance of AmICitedEshopSegmentGroupRequest from a dict
am_i_cited_eshop_segment_group_request_from_dict = AmICitedEshopSegmentGroupRequest.from_dict(am_i_cited_eshop_segment_group_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


