# SiteHealthCruxSchema

Chrome UX Report field data for the target, at whatever coverage was available (``coverage`` is ``\"origin\"`` or ``\"none\"``).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**coverage** | **str** |  | 
**ttfb_p75_ms** | **int** |  | [optional] 
**lcp_p75_ms** | **int** |  | [optional] 
**inp_p75_ms** | **int** |  | [optional] 
**fcp_p75_ms** | **int** |  | [optional] 
**cls_p75** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.site_health_crux_schema import SiteHealthCruxSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteHealthCruxSchema from a JSON string
site_health_crux_schema_instance = SiteHealthCruxSchema.from_json(json)
# print the JSON string representation of the object
print(SiteHealthCruxSchema.to_json())

# convert the object into a dict
site_health_crux_schema_dict = site_health_crux_schema_instance.to_dict()
# create an instance of SiteHealthCruxSchema from a dict
site_health_crux_schema_from_dict = SiteHealthCruxSchema.from_dict(site_health_crux_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


