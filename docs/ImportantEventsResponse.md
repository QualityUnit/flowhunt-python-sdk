# ImportantEventsResponse

Every matching event in the requested window, plus per-slice coverage.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start_date** | **date** |  | 
**end_date** | **date** |  | 
**requested_country_codes** | **List[str]** |  | 
**events** | [**List[ImportantEventSchema]**](ImportantEventSchema.md) |  | 
**partial** | **bool** |  | 
**coverage** | [**List[ImportantEventsCoverageEntrySchema]**](ImportantEventsCoverageEntrySchema.md) |  | 

## Example

```python
from flowhunt.models.important_events_response import ImportantEventsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ImportantEventsResponse from a JSON string
important_events_response_instance = ImportantEventsResponse.from_json(json)
# print the JSON string representation of the object
print(ImportantEventsResponse.to_json())

# convert the object into a dict
important_events_response_dict = important_events_response_instance.to_dict()
# create an instance of ImportantEventsResponse from a dict
important_events_response_from_dict = ImportantEventsResponse.from_dict(important_events_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


