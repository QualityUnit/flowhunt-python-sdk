# SiteAuditLinkPointSchema

One page as a point on the links-against-performance chart.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**inbound_internal** | **int** |  | 
**outbound_internal** | **int** |  | 
**inbound_internal_body** | **int** |  | [optional] [default to 0]
**outbound_internal_body** | **int** |  | [optional] [default to 0]
**inbound_internal_paragraph** | **int** |  | [optional] [default to 0]
**click_depth** | **int** |  | [optional] 
**pagerank** | **float** |  | [optional] 
**organic_clicks** | **int** |  | [optional] 
**organic_impressions** | **int** |  | [optional] 
**organic_position** | **float** |  | [optional] 
**organic_queries** | **int** |  | [optional] 
**word_count** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.site_audit_link_point_schema import SiteAuditLinkPointSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditLinkPointSchema from a JSON string
site_audit_link_point_schema_instance = SiteAuditLinkPointSchema.from_json(json)
# print the JSON string representation of the object
print(SiteAuditLinkPointSchema.to_json())

# convert the object into a dict
site_audit_link_point_schema_dict = site_audit_link_point_schema_instance.to_dict()
# create an instance of SiteAuditLinkPointSchema from a dict
site_audit_link_point_schema_from_dict = SiteAuditLinkPointSchema.from_dict(site_audit_link_point_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


