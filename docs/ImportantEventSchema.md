# ImportantEventSchema

One holiday or Google Search status record, normalized to one shape.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**event_key** | **str** |  | 
**revision_key** | **str** |  | 
**source** | [**ImportantEventSource**](ImportantEventSource.md) |  | 
**source_url** | **str** |  | 
**kind** | [**ImportantEventKind**](ImportantEventKind.md) |  | 
**name** | **str** |  | 
**start_date** | **date** |  | 
**end_date** | **date** |  | 
**country_code** | **str** |  | 
**subdivision_codes** | **List[str]** |  | 
**holiday_types** | **List[str]** |  | 
**national_holiday** | **bool** |  | 
**source_begin_at** | **datetime** |  | 
**source_end_at** | **datetime** |  | 
**provider_modified_at** | **datetime** |  | 
**owner** | **str** |  | 

## Example

```python
from flowhunt.models.important_event_schema import ImportantEventSchema

# TODO update the JSON string below
json = "{}"
# create an instance of ImportantEventSchema from a JSON string
important_event_schema_instance = ImportantEventSchema.from_json(json)
# print the JSON string representation of the object
print(ImportantEventSchema.to_json())

# convert the object into a dict
important_event_schema_dict = important_event_schema_instance.to_dict()
# create an instance of ImportantEventSchema from a dict
important_event_schema_from_dict = ImportantEventSchema.from_dict(important_event_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


