# SaturationDayResponse

Carry one day's delivery ratios without inventing missing reach.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **date** |  | 
**spend_micros** | **int** |  | 
**impressions** | **int** |  | 
**reach** | **int** |  | 
**clicks** | **int** |  | 
**ctr** | **float** |  | 
**frequency** | **float** |  | 

## Example

```python
from flowhunt.models.saturation_day_response import SaturationDayResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SaturationDayResponse from a JSON string
saturation_day_response_instance = SaturationDayResponse.from_json(json)
# print the JSON string representation of the object
print(SaturationDayResponse.to_json())

# convert the object into a dict
saturation_day_response_dict = saturation_day_response_instance.to_dict()
# create an instance of SaturationDayResponse from a dict
saturation_day_response_from_dict = SaturationDayResponse.from_dict(saturation_day_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


