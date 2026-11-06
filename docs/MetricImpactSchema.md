# MetricImpactSchema

One metric's complete, honest answer within a multi-metric response.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**metric** | [**ImpactMetricSchema**](ImpactMetricSchema.md) |  | 
**status** | [**ImpactStatus**](ImpactStatus.md) |  | 
**reason** | [**ImpactReason**](ImpactReason.md) |  | 
**available_through** | **date** |  | 
**currency_code** | **str** |  | 
**baseline** | [**WindowMeasurementSchema**](WindowMeasurementSchema.md) |  | 
**lead_up** | [**WindowMeasurementSchema**](WindowMeasurementSchema.md) |  | 
**after** | [**WindowMeasurementSchema**](WindowMeasurementSchema.md) |  | 
**lead_vs_baseline_pct** | **float** |  | 
**lead_vs_baseline_abs** | **float** |  | 
**lead_percent_reason** | [**ImpactReason**](ImpactReason.md) |  | 
**after_vs_baseline_pct** | **float** |  | 
**after_vs_baseline_abs** | **float** |  | 
**after_percent_reason** | [**ImpactReason**](ImpactReason.md) |  | 
**daily** | [**List[ImpactDailyPointSchema]**](ImpactDailyPointSchema.md) |  | 
**yoy** | [**YoyMeasurementSchema**](YoyMeasurementSchema.md) |  | 

## Example

```python
from flowhunt.models.metric_impact_schema import MetricImpactSchema

# TODO update the JSON string below
json = "{}"
# create an instance of MetricImpactSchema from a JSON string
metric_impact_schema_instance = MetricImpactSchema.from_json(json)
# print the JSON string representation of the object
print(MetricImpactSchema.to_json())

# convert the object into a dict
metric_impact_schema_dict = metric_impact_schema_instance.to_dict()
# create an instance of MetricImpactSchema from a dict
metric_impact_schema_from_dict = MetricImpactSchema.from_dict(metric_impact_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


