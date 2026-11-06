# SiteAuditPlacementCountSchema

How many internal links sit in one place on the page.  ``target_pages`` and ``source_pages`` are what tell a navigation block from an editorial one: a nav links from every page to a handful, and body links are the other way round.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**placement** | **str** |  | 
**links** | **int** |  | 
**target_pages** | **int** |  | 
**source_pages** | **int** |  | 
**nofollow_links** | **int** |  | 

## Example

```python
from flowhunt.models.site_audit_placement_count_schema import SiteAuditPlacementCountSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditPlacementCountSchema from a JSON string
site_audit_placement_count_schema_instance = SiteAuditPlacementCountSchema.from_json(json)
# print the JSON string representation of the object
print(SiteAuditPlacementCountSchema.to_json())

# convert the object into a dict
site_audit_placement_count_schema_dict = site_audit_placement_count_schema_instance.to_dict()
# create an instance of SiteAuditPlacementCountSchema from a dict
site_audit_placement_count_schema_from_dict = SiteAuditPlacementCountSchema.from_dict(site_audit_placement_count_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


