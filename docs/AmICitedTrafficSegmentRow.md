# AmICitedTrafficSegmentRow

One country or device, and what it sent across every organic source.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **str** |  | 
**clicks** | **int** |  | 
**impressions** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_traffic_segment_row import AmICitedTrafficSegmentRow

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedTrafficSegmentRow from a JSON string
am_i_cited_traffic_segment_row_instance = AmICitedTrafficSegmentRow.from_json(json)
# print the JSON string representation of the object
print(AmICitedTrafficSegmentRow.to_json())

# convert the object into a dict
am_i_cited_traffic_segment_row_dict = am_i_cited_traffic_segment_row_instance.to_dict()
# create an instance of AmICitedTrafficSegmentRow from a dict
am_i_cited_traffic_segment_row_from_dict = AmICitedTrafficSegmentRow.from_dict(am_i_cited_traffic_segment_row_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


