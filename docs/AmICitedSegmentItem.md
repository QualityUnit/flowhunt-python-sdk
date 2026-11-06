# AmICitedSegmentItem

One of the most cited items in a segment (a page, or a subreddit).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** |  | 
**url** | **str** |  | [optional] 
**title** | **str** |  | [optional] 
**citations** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_segment_item import AmICitedSegmentItem

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSegmentItem from a JSON string
am_i_cited_segment_item_instance = AmICitedSegmentItem.from_json(json)
# print the JSON string representation of the object
print(AmICitedSegmentItem.to_json())

# convert the object into a dict
am_i_cited_segment_item_dict = am_i_cited_segment_item_instance.to_dict()
# create an instance of AmICitedSegmentItem from a dict
am_i_cited_segment_item_from_dict = AmICitedSegmentItem.from_dict(am_i_cited_segment_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


