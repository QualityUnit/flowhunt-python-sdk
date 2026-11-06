# AmICitedContentChangeAgeBandResponse

Changes grouped by how long ago they happened.  Every band is present even when empty, so the axis is the same shape on every domain and two reads can be compared by eye.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**band** | **str** |  | 
**change_type** | **str** |  | 
**changes** | **int** |  | 
**hits** | **int** |  | 
**clicks** | **int** |  | 
**impressions** | **int** |  | 
**position** | **float** |  | [optional] 
**median_days_to_first_click** | **float** |  | [optional] 
**median_days_impression_to_click** | **float** |  | [optional] 
**median_days_to_first_impression** | **float** |  | [optional] 
**indexing_sample** | **int** |  | [optional] [default to 0]
**indexing_shown** | **int** |  | [optional] [default to 0]
**median_days_to_first_impression_all** | **float** |  | [optional] 
**indexing_sample_all** | **int** |  | [optional] [default to 0]
**indexing_shown_all** | **int** |  | [optional] [default to 0]
**median_days_waiting** | **float** |  | [optional] 
**median_days_waiting_all** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_content_change_age_band_response import AmICitedContentChangeAgeBandResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedContentChangeAgeBandResponse from a JSON string
am_i_cited_content_change_age_band_response_instance = AmICitedContentChangeAgeBandResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedContentChangeAgeBandResponse.to_json())

# convert the object into a dict
am_i_cited_content_change_age_band_response_dict = am_i_cited_content_change_age_band_response_instance.to_dict()
# create an instance of AmICitedContentChangeAgeBandResponse from a dict
am_i_cited_content_change_age_band_response_from_dict = AmICitedContentChangeAgeBandResponse.from_dict(am_i_cited_content_change_age_band_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


