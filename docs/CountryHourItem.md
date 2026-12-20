# CountryHourItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**country** | **str** |  | 
**hour** | **int** |  | 
**clicks** | **float** |  | 

## Example

```python
from flowhunt.models.country_hour_item import CountryHourItem

# TODO update the JSON string below
json = "{}"
# create an instance of CountryHourItem from a JSON string
country_hour_item_instance = CountryHourItem.from_json(json)
# print the JSON string representation of the object
print(CountryHourItem.to_json())

# convert the object into a dict
country_hour_item_dict = country_hour_item_instance.to_dict()
# create an instance of CountryHourItem from a dict
country_hour_item_from_dict = CountryHourItem.from_dict(country_hour_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


