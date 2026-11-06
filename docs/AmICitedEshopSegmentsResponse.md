# AmICitedEshopSegmentsResponse

Segment economics and the campaign plan derived from them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**segments** | [**List[AmICitedEshopSegmentPlan]**](AmICitedEshopSegmentPlan.md) |  | 
**currency_code** | **str** |  | 
**recency_threshold_days** | **int** | The boundary every segment was decided against: this shop&#39;s median days since a repeat customer&#39;s last order. Stated so the plan&#39;s rule can be read rather than taken on trust. Ninety where the shop has no repeat buyers yet, and null where the window produced no segments at all. | [optional] 
**median_aov_micros** | **int** | The boundary &#x60;aov_tier&#x60; is decided against: this shop&#39;s own median order value. Carried for the same reason the gap above is -- \&quot;premium is above 1.5x the median\&quot; is a rule a reader can only check against a median they can see. Null where the window produced no segments at all. | [optional] 
**segment_by** | **str** | The axis these labels were cut on -- the same value the &#x60;segment_by&#x60; query parameter accepts, echoed back rather than assumed by the page. | 
**axis_title** | **str** | This axis&#39;s short name, for the page header. | 
**axis_question** | **str** | The question this axis answers, sourced from the axis&#39;s own registry rather than duplicated here as a string literal. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_segments_response import AmICitedEshopSegmentsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopSegmentsResponse from a JSON string
am_i_cited_eshop_segments_response_instance = AmICitedEshopSegmentsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopSegmentsResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_segments_response_dict = am_i_cited_eshop_segments_response_instance.to_dict()
# create an instance of AmICitedEshopSegmentsResponse from a dict
am_i_cited_eshop_segments_response_from_dict = AmICitedEshopSegmentsResponse.from_dict(am_i_cited_eshop_segments_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


