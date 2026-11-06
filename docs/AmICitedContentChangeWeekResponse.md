# AmICitedContentChangeWeekResponse

One week of a changed page's organic traffic.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**week** | **date** |  | 
**clicks** | **int** |  | 
**impressions** | **int** |  | 
**position** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_content_change_week_response import AmICitedContentChangeWeekResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedContentChangeWeekResponse from a JSON string
am_i_cited_content_change_week_response_instance = AmICitedContentChangeWeekResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedContentChangeWeekResponse.to_json())

# convert the object into a dict
am_i_cited_content_change_week_response_dict = am_i_cited_content_change_week_response_instance.to_dict()
# create an instance of AmICitedContentChangeWeekResponse from a dict
am_i_cited_content_change_week_response_from_dict = AmICitedContentChangeWeekResponse.from_dict(am_i_cited_content_change_week_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


