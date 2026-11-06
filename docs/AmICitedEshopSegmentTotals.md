# AmICitedEshopSegmentTotals

One RFM segment, and what it is worth.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**segment** | **str** |  | 
**customers** | **int** |  | 
**monetary_micros** | **int** |  | 
**contribution_micros** | **int** |  | 
**orders** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_segment_totals import AmICitedEshopSegmentTotals

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopSegmentTotals from a JSON string
am_i_cited_eshop_segment_totals_instance = AmICitedEshopSegmentTotals.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopSegmentTotals.to_json())

# convert the object into a dict
am_i_cited_eshop_segment_totals_dict = am_i_cited_eshop_segment_totals_instance.to_dict()
# create an instance of AmICitedEshopSegmentTotals from a dict
am_i_cited_eshop_segment_totals_from_dict = AmICitedEshopSegmentTotals.from_dict(am_i_cited_eshop_segment_totals_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


