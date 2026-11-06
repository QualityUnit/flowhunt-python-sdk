# SiteHealthSitemapSectionSchema

One named group of URLs inside the sitemap.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**url_count** | **int** |  | 

## Example

```python
from flowhunt.models.site_health_sitemap_section_schema import SiteHealthSitemapSectionSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteHealthSitemapSectionSchema from a JSON string
site_health_sitemap_section_schema_instance = SiteHealthSitemapSectionSchema.from_json(json)
# print the JSON string representation of the object
print(SiteHealthSitemapSectionSchema.to_json())

# convert the object into a dict
site_health_sitemap_section_schema_dict = site_health_sitemap_section_schema_instance.to_dict()
# create an instance of SiteHealthSitemapSectionSchema from a dict
site_health_sitemap_section_schema_from_dict = SiteHealthSitemapSectionSchema.from_dict(site_health_sitemap_section_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


