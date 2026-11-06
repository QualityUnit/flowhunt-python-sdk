# SiteHealthPillarScoreSchema

One pillar's score, out of its fixed maximum.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pillar** | **str** |  | 
**score** | **int** |  | [optional] 
**max** | **int** |  | 
**check_ids** | **List[str]** |  | 

## Example

```python
from flowhunt.models.site_health_pillar_score_schema import SiteHealthPillarScoreSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteHealthPillarScoreSchema from a JSON string
site_health_pillar_score_schema_instance = SiteHealthPillarScoreSchema.from_json(json)
# print the JSON string representation of the object
print(SiteHealthPillarScoreSchema.to_json())

# convert the object into a dict
site_health_pillar_score_schema_dict = site_health_pillar_score_schema_instance.to_dict()
# create an instance of SiteHealthPillarScoreSchema from a dict
site_health_pillar_score_schema_from_dict = SiteHealthPillarScoreSchema.from_dict(site_health_pillar_score_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


