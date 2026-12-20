# CmsSourceUpdateRequest

Choose the one system that is the domain's CMS.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source** | [**AmICitedCmsSource**](AmICitedCmsSource.md) | wordpress, shopify, woocommerce, magento2, shoptet, biznisweb or upgates (needs that platform connected to the domain), or wix, github or mcp (needs &#x60;mcp_connector_ids&#x60;). Null clears the choice. | [optional] 
**mcp_connector_ids** | **List[str]** | MCP Connector ids of the CMS; required for wix, github, mcp. | [optional] 

## Example

```python
from flowhunt.models.cms_source_update_request import CmsSourceUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CmsSourceUpdateRequest from a JSON string
cms_source_update_request_instance = CmsSourceUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(CmsSourceUpdateRequest.to_json())

# convert the object into a dict
cms_source_update_request_dict = cms_source_update_request_instance.to_dict()
# create an instance of CmsSourceUpdateRequest from a dict
cms_source_update_request_from_dict = CmsSourceUpdateRequest.from_dict(cms_source_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


