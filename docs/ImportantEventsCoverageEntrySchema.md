# ImportantEventsCoverageEntrySchema

How one requested slice (provider/country/year) was answered.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source** | [**ImportantEventSource**](ImportantEventSource.md) |  | 
**country_code** | **str** |  | 
**year** | **int** |  | 
**status** | [**ImportantEventsCoverageStatus**](ImportantEventsCoverageStatus.md) |  | 
**fetched_at** | **datetime** |  | 
**stale_age_seconds** | **int** |  | 
**error_code** | **str** |  | 

## Example

```python
from flowhunt.models.important_events_coverage_entry_schema import ImportantEventsCoverageEntrySchema

# TODO update the JSON string below
json = "{}"
# create an instance of ImportantEventsCoverageEntrySchema from a JSON string
important_events_coverage_entry_schema_instance = ImportantEventsCoverageEntrySchema.from_json(json)
# print the JSON string representation of the object
print(ImportantEventsCoverageEntrySchema.to_json())

# convert the object into a dict
important_events_coverage_entry_schema_dict = important_events_coverage_entry_schema_instance.to_dict()
# create an instance of ImportantEventsCoverageEntrySchema from a dict
important_events_coverage_entry_schema_from_dict = ImportantEventsCoverageEntrySchema.from_dict(important_events_coverage_entry_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


