# SiteHealthPageSchema

One sampled page's fetch result, independent of which checks it fed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**section** | **str** |  | 
**status_code** | **int** |  | [optional] 
**final_url** | **str** |  | [optional] 
**redirect_hops** | **int** |  | [optional] [default to 0]
**ttfb_ms** | **int** |  | [optional] 
**response_ms** | **int** |  | [optional] 
**bytes** | **int** |  | [optional] 
**issue_codes** | **List[str]** |  | [optional] 
**note_codes** | **List[str]** |  | [optional] 

## Example

```python
from flowhunt.models.site_health_page_schema import SiteHealthPageSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteHealthPageSchema from a JSON string
site_health_page_schema_instance = SiteHealthPageSchema.from_json(json)
# print the JSON string representation of the object
print(SiteHealthPageSchema.to_json())

# convert the object into a dict
site_health_page_schema_dict = site_health_page_schema_instance.to_dict()
# create an instance of SiteHealthPageSchema from a dict
site_health_page_schema_from_dict = SiteHealthPageSchema.from_dict(site_health_page_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


