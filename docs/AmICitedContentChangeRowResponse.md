# AmICitedContentChangeRowResponse

One URL we published or edited, and what it earned since.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page** | **str** |  | 
**page_dirpath** | **str** |  | 
**change_type** | **str** |  | 
**changed_on** | **date** |  | 
**change_source** | **str** |  | 
**age_days** | **int** |  | 
**verdict** | **str** |  | 
**clicks** | **int** |  | 
**impressions** | **int** |  | 
**position** | **float** |  | [optional] 
**recent_clicks** | **int** |  | [optional] [default to 0]
**previous_clicks** | **int** |  | [optional] [default to 0]
**clicks_change** | **int** |  | [optional] 
**first_impression_date** | **date** |  | [optional] 
**first_click_date** | **date** |  | [optional] 
**days_to_first_click** | **int** |  | [optional] 
**days_impression_to_click** | **int** |  | [optional] 
**restamped** | **bool** |  | [optional] [default to False]
**change_dates** | **List[date]** |  | [optional] 
**before_clicks** | **int** |  | [optional] 
**after_clicks** | **int** |  | [optional] 
**before_impressions** | **int** |  | [optional] 
**after_impressions** | **int** |  | [optional] 
**before_position** | **float** |  | [optional] 
**after_position** | **float** |  | [optional] 
**clicks_delta** | **int** |  | [optional] 
**impressions_delta** | **int** |  | [optional] 
**weekly** | [**List[AmICitedContentChangeWeekResponse]**](AmICitedContentChangeWeekResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_content_change_row_response import AmICitedContentChangeRowResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedContentChangeRowResponse from a JSON string
am_i_cited_content_change_row_response_instance = AmICitedContentChangeRowResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedContentChangeRowResponse.to_json())

# convert the object into a dict
am_i_cited_content_change_row_response_dict = am_i_cited_content_change_row_response_instance.to_dict()
# create an instance of AmICitedContentChangeRowResponse from a dict
am_i_cited_content_change_row_response_from_dict = AmICitedContentChangeRowResponse.from_dict(am_i_cited_content_change_row_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


