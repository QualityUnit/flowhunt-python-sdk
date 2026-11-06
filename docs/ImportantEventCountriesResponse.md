# ImportantEventCountriesResponse

The supported-country catalog, sorted by name, with its freshness state.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**countries** | [**List[ImportantEventCountrySchema]**](ImportantEventCountrySchema.md) |  | 
**status** | [**ImportantEventsCoverageStatus**](ImportantEventsCoverageStatus.md) |  | 
**fetched_at** | **datetime** |  | 
**stale_age_seconds** | **int** |  | 

## Example

```python
from flowhunt.models.important_event_countries_response import ImportantEventCountriesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ImportantEventCountriesResponse from a JSON string
important_event_countries_response_instance = ImportantEventCountriesResponse.from_json(json)
# print the JSON string representation of the object
print(ImportantEventCountriesResponse.to_json())

# convert the object into a dict
important_event_countries_response_dict = important_event_countries_response_instance.to_dict()
# create an instance of ImportantEventCountriesResponse from a dict
important_event_countries_response_from_dict = ImportantEventCountriesResponse.from_dict(important_event_countries_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


