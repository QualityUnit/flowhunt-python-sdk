# AmICitedPlatformConnectionsResponse

All mappings persisted for one domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**connections** | [**List[AmICitedPlatformConnectionResponse]**](AmICitedPlatformConnectionResponse.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_platform_connections_response import AmICitedPlatformConnectionsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPlatformConnectionsResponse from a JSON string
am_i_cited_platform_connections_response_instance = AmICitedPlatformConnectionsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedPlatformConnectionsResponse.to_json())

# convert the object into a dict
am_i_cited_platform_connections_response_dict = am_i_cited_platform_connections_response_instance.to_dict()
# create an instance of AmICitedPlatformConnectionsResponse from a dict
am_i_cited_platform_connections_response_from_dict = AmICitedPlatformConnectionsResponse.from_dict(am_i_cited_platform_connections_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


