# AmICitedContentChangeTimelineDayResponse

One day of the change timeline.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**day** | **date** |  | 
**published** | **int** |  | [optional] [default to 0]
**edited** | **int** |  | [optional] [default to 0]
**clicks** | **int** |  | [optional] [default to 0]
**impressions** | **int** |  | [optional] [default to 0]

## Example

```python
from flowhunt.models.am_i_cited_content_change_timeline_day_response import AmICitedContentChangeTimelineDayResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedContentChangeTimelineDayResponse from a JSON string
am_i_cited_content_change_timeline_day_response_instance = AmICitedContentChangeTimelineDayResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedContentChangeTimelineDayResponse.to_json())

# convert the object into a dict
am_i_cited_content_change_timeline_day_response_dict = am_i_cited_content_change_timeline_day_response_instance.to_dict()
# create an instance of AmICitedContentChangeTimelineDayResponse from a dict
am_i_cited_content_change_timeline_day_response_from_dict = AmICitedContentChangeTimelineDayResponse.from_dict(am_i_cited_content_change_timeline_day_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


