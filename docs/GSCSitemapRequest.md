# GSCSitemapRequest

One sitemap mutation for the mapped property.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**feedpath** | **str** |  | 

## Example

```python
from flowhunt.models.gsc_sitemap_request import GSCSitemapRequest

# TODO update the JSON string below
json = "{}"
# create an instance of GSCSitemapRequest from a JSON string
gsc_sitemap_request_instance = GSCSitemapRequest.from_json(json)
# print the JSON string representation of the object
print(GSCSitemapRequest.to_json())

# convert the object into a dict
gsc_sitemap_request_dict = gsc_sitemap_request_instance.to_dict()
# create an instance of GSCSitemapRequest from a dict
gsc_sitemap_request_from_dict = GSCSitemapRequest.from_dict(gsc_sitemap_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


