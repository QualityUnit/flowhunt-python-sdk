# WindowMeasurementSchema

One window's own comparable figure: a per-day mean, plus its evidence.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**window** | [**ImpactDateWindowSchema**](ImpactDateWindowSchema.md) |  | 
**status** | [**WindowStatus**](WindowStatus.md) |  | 
**valid_days** | **int** |  | 
**total_days** | **int** |  | 
**total** | **float** |  | 
**per_day_value** | **float** |  | 

## Example

```python
from flowhunt.models.window_measurement_schema import WindowMeasurementSchema

# TODO update the JSON string below
json = "{}"
# create an instance of WindowMeasurementSchema from a JSON string
window_measurement_schema_instance = WindowMeasurementSchema.from_json(json)
# print the JSON string representation of the object
print(WindowMeasurementSchema.to_json())

# convert the object into a dict
window_measurement_schema_dict = window_measurement_schema_instance.to_dict()
# create an instance of WindowMeasurementSchema from a dict
window_measurement_schema_from_dict = WindowMeasurementSchema.from_dict(window_measurement_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


