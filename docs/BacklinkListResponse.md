# BacklinkListResponse

One page of backlinks and the whole domain's aggregate summary.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backlinks** | [**List[BacklinkSchema]**](BacklinkSchema.md) |  | [optional] 
**summary** | [**BacklinkSummarySchema**](BacklinkSummarySchema.md) |  | 
**total** | **int** |  | [optional] [default to 0]
**page** | **int** |  | [optional] [default to 1]
**page_size** | **int** |  | [optional] [default to 50]

## Example

```python
from flowhunt.models.backlink_list_response import BacklinkListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BacklinkListResponse from a JSON string
backlink_list_response_instance = BacklinkListResponse.from_json(json)
# print the JSON string representation of the object
print(BacklinkListResponse.to_json())

# convert the object into a dict
backlink_list_response_dict = backlink_list_response_instance.to_dict()
# create an instance of BacklinkListResponse from a dict
backlink_list_response_from_dict = BacklinkListResponse.from_dict(backlink_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


