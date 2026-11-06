# PublicStatusPageResponse

Public status-page response.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** |  | 
**overall_status** | **str** |  | 
**monitors** | [**List[PublicStatusMonitorSchema]**](PublicStatusMonitorSchema.md) |  | [optional] [default to []]
**incidents** | [**List[PublicStatusIncidentSchema]**](PublicStatusIncidentSchema.md) |  | [optional] [default to []]

## Example

```python
from flowhunt.models.public_status_page_response import PublicStatusPageResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PublicStatusPageResponse from a JSON string
public_status_page_response_instance = PublicStatusPageResponse.from_json(json)
# print the JSON string representation of the object
print(PublicStatusPageResponse.to_json())

# convert the object into a dict
public_status_page_response_dict = public_status_page_response_instance.to_dict()
# create an instance of PublicStatusPageResponse from a dict
public_status_page_response_from_dict = PublicStatusPageResponse.from_dict(public_status_page_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


