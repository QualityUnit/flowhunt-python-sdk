# LinkedInAudienceRowResponse

Carry one LinkedIn audience segment and its efficiency shares.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**segment_id** | **str** |  | 
**segment_name** | **str** |  | 
**spend_micros** | **int** |  | 
**impressions** | **int** |  | 
**clicks** | **int** |  | 
**link_clicks** | **int** |  | 
**conversions** | **float** |  | 
**leads** | **int** |  | 
**ctr** | **float** |  | 
**cpc_micros** | **float** |  | 
**cpa_micros** | **float** |  | 
**spend_share** | **float** |  | 
**impression_share** | **float** |  | 
**conversion_share** | **float** |  | 
**over_served_index** | **float** |  | 

## Example

```python
from flowhunt.models.linked_in_audience_row_response import LinkedInAudienceRowResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInAudienceRowResponse from a JSON string
linked_in_audience_row_response_instance = LinkedInAudienceRowResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInAudienceRowResponse.to_json())

# convert the object into a dict
linked_in_audience_row_response_dict = linked_in_audience_row_response_instance.to_dict()
# create an instance of LinkedInAudienceRowResponse from a dict
linked_in_audience_row_response_from_dict = LinkedInAudienceRowResponse.from_dict(linked_in_audience_row_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


