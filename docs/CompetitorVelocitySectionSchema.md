# CompetitorVelocitySectionSchema

Windowed sitemap publishing activity for one host section.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **str** |  | 
**is_own_domain** | **bool** |  | 
**path** | **str** |  | 
**depth** | **int** |  | 
**added** | **int** |  | 
**removed** | **int** |  | 
**edited** | **int** |  | [optional] 
**changed_total** | **int** |  | 
**url_count** | **int** |  | [optional] 
**change_rate** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.competitor_velocity_section_schema import CompetitorVelocitySectionSchema

# TODO update the JSON string below
json = "{}"
# create an instance of CompetitorVelocitySectionSchema from a JSON string
competitor_velocity_section_schema_instance = CompetitorVelocitySectionSchema.from_json(json)
# print the JSON string representation of the object
print(CompetitorVelocitySectionSchema.to_json())

# convert the object into a dict
competitor_velocity_section_schema_dict = competitor_velocity_section_schema_instance.to_dict()
# create an instance of CompetitorVelocitySectionSchema from a dict
competitor_velocity_section_schema_from_dict = CompetitorVelocitySectionSchema.from_dict(competitor_velocity_section_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


