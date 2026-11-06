# SiteHealthLlmsTxtSchema

What /llms.txt said, independent of which checks it fed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**present** | **bool** |  | 
**status_code** | **int** |  | [optional] 
**validator_score** | **float** |  | [optional] 
**failed_check_ids** | **List[str]** |  | 

## Example

```python
from flowhunt.models.site_health_llms_txt_schema import SiteHealthLlmsTxtSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteHealthLlmsTxtSchema from a JSON string
site_health_llms_txt_schema_instance = SiteHealthLlmsTxtSchema.from_json(json)
# print the JSON string representation of the object
print(SiteHealthLlmsTxtSchema.to_json())

# convert the object into a dict
site_health_llms_txt_schema_dict = site_health_llms_txt_schema_instance.to_dict()
# create an instance of SiteHealthLlmsTxtSchema from a dict
site_health_llms_txt_schema_from_dict = SiteHealthLlmsTxtSchema.from_dict(site_health_llms_txt_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


