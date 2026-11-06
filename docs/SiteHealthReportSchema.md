# SiteHealthReportSchema

The whole scored report, as the poll endpoint returns it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**score** | **int** |  | [optional] 
**pillars** | [**List[SiteHealthPillarScoreSchema]**](SiteHealthPillarScoreSchema.md) |  | 
**checks** | [**List[SiteHealthCheckSchema]**](SiteHealthCheckSchema.md) |  | 
**pages** | [**List[SiteHealthPageSchema]**](SiteHealthPageSchema.md) |  | 
**robots** | [**SiteHealthRobotsSchema**](SiteHealthRobotsSchema.md) |  | [optional] 
**sitemap** | [**SiteHealthSitemapSchema**](SiteHealthSitemapSchema.md) |  | [optional] 
**llms_txt** | [**SiteHealthLlmsTxtSchema**](SiteHealthLlmsTxtSchema.md) |  | [optional] 
**crux** | [**SiteHealthCruxSchema**](SiteHealthCruxSchema.md) |  | [optional] 
**fixes** | [**List[SiteHealthFixSchema]**](SiteHealthFixSchema.md) |  | 
**sampled_count** | **int** |  | [optional] [default to 0]
**duration_ms** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.site_health_report_schema import SiteHealthReportSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteHealthReportSchema from a JSON string
site_health_report_schema_instance = SiteHealthReportSchema.from_json(json)
# print the JSON string representation of the object
print(SiteHealthReportSchema.to_json())

# convert the object into a dict
site_health_report_schema_dict = site_health_report_schema_instance.to_dict()
# create an instance of SiteHealthReportSchema from a dict
site_health_report_schema_from_dict = SiteHealthReportSchema.from_dict(site_health_report_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


