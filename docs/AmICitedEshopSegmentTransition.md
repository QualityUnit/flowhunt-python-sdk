# AmICitedEshopSegmentTransition

One cell of the matrix: everybody who made the same move.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**from_segment** | **str** | The bucket these customers held as of the comparison date. Null when they had not ordered at all by then -- an acquisition, which is not a move out of any bucket and is reported as its own thing rather than folded into one. | 
**to_segment** | **str** |  | 
**customers** | **int** |  | 
**monetary_micros** | **int** | What these customers earned the shop between the two dates, not their lifetime worth. A cell that held its bucket without ordering carries zero, which is the fact. | 
**contribution_micros** | **int** |  | 
**is_acquisition** | **bool** |  | 
**is_move** | **bool** | Whether these customers changed bucket. False for an acquisition, which had no bucket to change out of. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_segment_transition import AmICitedEshopSegmentTransition

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopSegmentTransition from a JSON string
am_i_cited_eshop_segment_transition_instance = AmICitedEshopSegmentTransition.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopSegmentTransition.to_json())

# convert the object into a dict
am_i_cited_eshop_segment_transition_dict = am_i_cited_eshop_segment_transition_instance.to_dict()
# create an instance of AmICitedEshopSegmentTransition from a dict
am_i_cited_eshop_segment_transition_from_dict = AmICitedEshopSegmentTransition.from_dict(am_i_cited_eshop_segment_transition_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


