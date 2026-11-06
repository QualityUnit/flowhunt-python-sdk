# AmICitedIndexBloatSitemapResponse

What the sitemap observation ledger says about one URL.  Absent on a row means the ledger has nothing for that URL. On a host we have only crawled since March that says nothing about February, which is what `sitemap_observed_since` on the report exists to bound.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**in_sitemap** | **bool** |  | 
**first_seen** | **date** |  | [optional] 
**last_seen** | **date** |  | [optional] 
**lastmod** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_index_bloat_sitemap_response import AmICitedIndexBloatSitemapResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedIndexBloatSitemapResponse from a JSON string
am_i_cited_index_bloat_sitemap_response_instance = AmICitedIndexBloatSitemapResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedIndexBloatSitemapResponse.to_json())

# convert the object into a dict
am_i_cited_index_bloat_sitemap_response_dict = am_i_cited_index_bloat_sitemap_response_instance.to_dict()
# create an instance of AmICitedIndexBloatSitemapResponse from a dict
am_i_cited_index_bloat_sitemap_response_from_dict = AmICitedIndexBloatSitemapResponse.from_dict(am_i_cited_index_bloat_sitemap_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


