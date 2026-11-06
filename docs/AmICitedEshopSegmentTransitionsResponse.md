# AmICitedEshopSegmentTransitionsResponse

The migration matrix, and the two rulers its two ends were measured by.  A cell nobody falls in is absent rather than zero, so the grid is drawn from ``buckets`` and filled from ``transitions`` -- an absent cell is a fact about the shop, not a hole in the payload.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**transitions** | [**List[AmICitedEshopSegmentTransition]**](AmICitedEshopSegmentTransition.md) |  | 
**order_transition_times** | [**List[AmICitedEshopOrderTransitionTime]**](AmICitedEshopOrderTransitionTime.md) | Observed pairs only. No row means nobody made that transition. | 
**currency_code** | **str** |  | 
**as_of_before** | **str** | The comparison date every customer&#39;s earlier bucket was recomputed as of. | 
**as_of_after** | **str** | The current date every customer&#39;s later bucket was recomputed as of. | 
**buckets** | **List[str]** | Every bucket appearing on either side, in this axis&#39;s own display order, so both edges of the grid can be laid out before the cells are placed. | 
**acquired** | **int** | Customers who had not ordered at all as of the comparison date. | 
**moved** | **int** | Customers who now hold a different bucket. | 
**held** | **int** | Customers still in the bucket they were in. | 
**before_recency_threshold_days** | **int** | The shop&#39;s median days since a repeat customer&#39;s last order as of the comparison date -- the boundary that side&#39;s buckets were decided against. Recomputed per side rather than shared, because a single ruler across two dates would report its own drift as movement. Null where the two dates produced no rows. | [optional] 
**after_recency_threshold_days** | **int** | The same boundary as of the current date. Differing from the one above means part of the movement below is the shop&#39;s boundary drifting rather than its customers changing. | [optional] 
**segment_by** | **str** | The axis these labels were cut on, echoed back rather than assumed by the page. | 
**axis_title** | **str** | This axis&#39;s short name, for the page header. | 
**axis_question** | **str** | The question this axis answers, sourced from the axis&#39;s own registry rather than duplicated here as a string literal. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_segment_transitions_response import AmICitedEshopSegmentTransitionsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopSegmentTransitionsResponse from a JSON string
am_i_cited_eshop_segment_transitions_response_instance = AmICitedEshopSegmentTransitionsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopSegmentTransitionsResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_segment_transitions_response_dict = am_i_cited_eshop_segment_transitions_response_instance.to_dict()
# create an instance of AmICitedEshopSegmentTransitionsResponse from a dict
am_i_cited_eshop_segment_transitions_response_from_dict = AmICitedEshopSegmentTransitionsResponse.from_dict(am_i_cited_eshop_segment_transitions_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


