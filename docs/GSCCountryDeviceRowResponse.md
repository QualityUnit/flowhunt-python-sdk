# GSCCountryDeviceRowResponse

One (country, device) cell of the window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**country** | **str** |  | 
**device** | **str** |  | 
**clicks** | **int** |  | 
**impressions** | **int** |  | 
**ctr** | **float** |  | 
**average_position** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.gsc_country_device_row_response import GSCCountryDeviceRowResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GSCCountryDeviceRowResponse from a JSON string
gsc_country_device_row_response_instance = GSCCountryDeviceRowResponse.from_json(json)
# print the JSON string representation of the object
print(GSCCountryDeviceRowResponse.to_json())

# convert the object into a dict
gsc_country_device_row_response_dict = gsc_country_device_row_response_instance.to_dict()
# create an instance of GSCCountryDeviceRowResponse from a dict
gsc_country_device_row_response_from_dict = GSCCountryDeviceRowResponse.from_dict(gsc_country_device_row_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


