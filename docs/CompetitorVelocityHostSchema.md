# CompetitorVelocityHostSchema

Windowed sitemap publishing activity for one scoped host.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **str** |  | 
**is_own_domain** | **bool** |  | 
**has_data** | **bool** |  | 
**observed_since** | **date** |  | [optional] 
**url_total** | **int** |  | 
**lastmod_coverage** | **float** |  | 
**edits_measurable** | **bool** |  | 
**added** | **int** |  | 
**removed** | **int** |  | 
**edited** | **int** |  | [optional] 
**restamped_days** | **int** |  | 
**baseline_days** | **int** |  | 
**bulk_days** | **int** |  | 
**history_covers_window** | **bool** |  | 

## Example

```python
from flowhunt.models.competitor_velocity_host_schema import CompetitorVelocityHostSchema

# TODO update the JSON string below
json = "{}"
# create an instance of CompetitorVelocityHostSchema from a JSON string
competitor_velocity_host_schema_instance = CompetitorVelocityHostSchema.from_json(json)
# print the JSON string representation of the object
print(CompetitorVelocityHostSchema.to_json())

# convert the object into a dict
competitor_velocity_host_schema_dict = competitor_velocity_host_schema_instance.to_dict()
# create an instance of CompetitorVelocityHostSchema from a dict
competitor_velocity_host_schema_from_dict = CompetitorVelocityHostSchema.from_dict(competitor_velocity_host_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


