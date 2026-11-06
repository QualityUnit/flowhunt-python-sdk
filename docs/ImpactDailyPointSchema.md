# ImpactDailyPointSchema

One measured UTC day, tagged by window and by which year it belongs to.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **date** |  | 
**value** | **float** |  | 
**window** | [**ImpactWindowKind**](ImpactWindowKind.md) |  | 
**year_offset** | **int** |  | 

## Example

```python
from flowhunt.models.impact_daily_point_schema import ImpactDailyPointSchema

# TODO update the JSON string below
json = "{}"
# create an instance of ImpactDailyPointSchema from a JSON string
impact_daily_point_schema_instance = ImpactDailyPointSchema.from_json(json)
# print the JSON string representation of the object
print(ImpactDailyPointSchema.to_json())

# convert the object into a dict
impact_daily_point_schema_dict = impact_daily_point_schema_instance.to_dict()
# create an instance of ImpactDailyPointSchema from a dict
impact_daily_point_schema_from_dict = ImpactDailyPointSchema.from_dict(impact_daily_point_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


