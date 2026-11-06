# AmICitedEshopSegmentRecencyBand

One band of days since the last order, and who is in it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**from_days** | **int** |  | 
**to_days** | **int** |  | 
**customers** | **int** |  | 
**is_tail** | **bool** | The final band holds everyone past the axis, not only those inside its own days, so the bands still sum to the segment. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_segment_recency_band import AmICitedEshopSegmentRecencyBand

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopSegmentRecencyBand from a JSON string
am_i_cited_eshop_segment_recency_band_instance = AmICitedEshopSegmentRecencyBand.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopSegmentRecencyBand.to_json())

# convert the object into a dict
am_i_cited_eshop_segment_recency_band_dict = am_i_cited_eshop_segment_recency_band_instance.to_dict()
# create an instance of AmICitedEshopSegmentRecencyBand from a dict
am_i_cited_eshop_segment_recency_band_from_dict = AmICitedEshopSegmentRecencyBand.from_dict(am_i_cited_eshop_segment_recency_band_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


