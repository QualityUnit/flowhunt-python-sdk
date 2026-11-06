# ImportantEventCountrySchema

One entry of the Nager.Date supported-country catalog.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** |  | 
**name** | **str** |  | 

## Example

```python
from flowhunt.models.important_event_country_schema import ImportantEventCountrySchema

# TODO update the JSON string below
json = "{}"
# create an instance of ImportantEventCountrySchema from a JSON string
important_event_country_schema_instance = ImportantEventCountrySchema.from_json(json)
# print the JSON string representation of the object
print(ImportantEventCountrySchema.to_json())

# convert the object into a dict
important_event_country_schema_dict = important_event_country_schema_instance.to_dict()
# create an instance of ImportantEventCountrySchema from a dict
important_event_country_schema_from_dict = ImportantEventCountrySchema.from_dict(important_event_country_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


