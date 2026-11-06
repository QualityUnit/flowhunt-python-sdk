# AmICitedAvailablePlatformResourcesResponse

Live resources selectable for a platform connection.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**resources** | [**List[AmICitedAvailablePlatformResourceResponse]**](AmICitedAvailablePlatformResourceResponse.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_available_platform_resources_response import AmICitedAvailablePlatformResourcesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAvailablePlatformResourcesResponse from a JSON string
am_i_cited_available_platform_resources_response_instance = AmICitedAvailablePlatformResourcesResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedAvailablePlatformResourcesResponse.to_json())

# convert the object into a dict
am_i_cited_available_platform_resources_response_dict = am_i_cited_available_platform_resources_response_instance.to_dict()
# create an instance of AmICitedAvailablePlatformResourcesResponse from a dict
am_i_cited_available_platform_resources_response_from_dict = AmICitedAvailablePlatformResourcesResponse.from_dict(am_i_cited_available_platform_resources_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


