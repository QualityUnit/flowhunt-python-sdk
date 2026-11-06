# YoyMeasurementSchema

Last year's same comparison, for the two \"vs last year\" deltas.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**YoyStatus**](YoyStatus.md) |  | 
**prior_occurrence_date** | **date** |  | 
**baseline** | [**WindowMeasurementSchema**](WindowMeasurementSchema.md) |  | 
**lead_up** | [**WindowMeasurementSchema**](WindowMeasurementSchema.md) |  | 
**after** | [**WindowMeasurementSchema**](WindowMeasurementSchema.md) |  | 
**lead_vs_last_year_pct** | **float** |  | 
**after_vs_last_year_pct** | **float** |  | 
**lead_prior_lift_pct** | **float** |  | 
**after_prior_lift_pct** | **float** |  | 
**daily** | [**List[ImpactDailyPointSchema]**](ImpactDailyPointSchema.md) |  | 

## Example

```python
from flowhunt.models.yoy_measurement_schema import YoyMeasurementSchema

# TODO update the JSON string below
json = "{}"
# create an instance of YoyMeasurementSchema from a JSON string
yoy_measurement_schema_instance = YoyMeasurementSchema.from_json(json)
# print the JSON string representation of the object
print(YoyMeasurementSchema.to_json())

# convert the object into a dict
yoy_measurement_schema_dict = yoy_measurement_schema_instance.to_dict()
# create an instance of YoyMeasurementSchema from a dict
yoy_measurement_schema_from_dict = YoyMeasurementSchema.from_dict(yoy_measurement_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


