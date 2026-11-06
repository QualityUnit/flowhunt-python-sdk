# SiteHealthSitemapSchema

What the sitemap(s) said, independent of which checks it fed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url_count** | **int** |  | [optional] [default to 0]
**url_count_is_lower_bound** | **bool** |  | [optional] [default to False]
**sections** | [**List[SiteHealthSitemapSectionSchema]**](SiteHealthSitemapSectionSchema.md) |  | 
**newest_lastmod** | **str** |  | [optional] 
**files_fetched** | **int** |  | [optional] [default to 0]
**files_failed** | **int** |  | [optional] [default to 0]

## Example

```python
from flowhunt.models.site_health_sitemap_schema import SiteHealthSitemapSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteHealthSitemapSchema from a JSON string
site_health_sitemap_schema_instance = SiteHealthSitemapSchema.from_json(json)
# print the JSON string representation of the object
print(SiteHealthSitemapSchema.to_json())

# convert the object into a dict
site_health_sitemap_schema_dict = site_health_sitemap_schema_instance.to_dict()
# create an instance of SiteHealthSitemapSchema from a dict
site_health_sitemap_schema_from_dict = SiteHealthSitemapSchema.from_dict(site_health_sitemap_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


