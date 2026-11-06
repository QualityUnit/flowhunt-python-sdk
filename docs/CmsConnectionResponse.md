# CmsConnectionResponse

Which CMS a domain uses.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**connected** | **bool** |  | 
**source** | **str** |  | [optional] 
**platform** | **str** |  | [optional] 
**site** | **str** |  | [optional] 
**content_types** | [**List[LinkResourceType]**](LinkResourceType.md) |  | [optional] 
**mcp_connector_ids** | **List[str]** |  | [optional] 

## Example

```python
from flowhunt.models.cms_connection_response import CmsConnectionResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CmsConnectionResponse from a JSON string
cms_connection_response_instance = CmsConnectionResponse.from_json(json)
# print the JSON string representation of the object
print(CmsConnectionResponse.to_json())

# convert the object into a dict
cms_connection_response_dict = cms_connection_response_instance.to_dict()
# create an instance of CmsConnectionResponse from a dict
cms_connection_response_from_dict = CmsConnectionResponse.from_dict(cms_connection_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


