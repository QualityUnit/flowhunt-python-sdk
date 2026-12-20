# LinkSiteSummarySchema

DataForSEO's backlink summary and organic estimate of a page or a site.  ``found`` is false when the link index has never seen the target.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target** | **str** |  | 
**found** | **bool** |  | [optional] [default to False]
**rank** | **int** |  | [optional] 
**spam_score** | **int** |  | [optional] 
**backlinks** | **int** |  | [optional] 
**referring_domains** | **int** |  | [optional] 
**referring_domains_nofollow** | **int** |  | [optional] 
**referring_main_domains** | **int** |  | [optional] 
**referring_ips** | **int** |  | [optional] 
**referring_subnets** | **int** |  | [optional] 
**referring_pages** | **int** |  | [optional] 
**referring_pages_nofollow** | **int** |  | [optional] 
**broken_backlinks** | **int** |  | [optional] 
**internal_links_count** | **int** |  | [optional] 
**external_links_count** | **int** |  | [optional] 
**first_seen** | **str** |  | [optional] 
**country** | **str** |  | [optional] 
**platform_types** | **List[str]** |  | [optional] 
**organic_keywords** | **int** |  | [optional] 
**organic_etv** | **float** |  | [optional] 
**link_attributes** | **Dict[str, int]** |  | [optional] 
**link_types** | **Dict[str, int]** |  | [optional] 
**link_locations** | **Dict[str, int]** |  | [optional] 
**link_countries** | **Dict[str, int]** |  | [optional] 
**link_tlds** | **Dict[str, int]** |  | [optional] 

## Example

```python
from flowhunt.models.link_site_summary_schema import LinkSiteSummarySchema

# TODO update the JSON string below
json = "{}"
# create an instance of LinkSiteSummarySchema from a JSON string
link_site_summary_schema_instance = LinkSiteSummarySchema.from_json(json)
# print the JSON string representation of the object
print(LinkSiteSummarySchema.to_json())

# convert the object into a dict
link_site_summary_schema_dict = link_site_summary_schema_instance.to_dict()
# create an instance of LinkSiteSummarySchema from a dict
link_site_summary_schema_from_dict = LinkSiteSummarySchema.from_dict(link_site_summary_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


