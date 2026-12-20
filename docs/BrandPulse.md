# BrandPulse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start** | **str** |  | 
**end** | **str** |  | 
**hours** | **int** |  | 
**impressions** | **float** |  | 
**expected_impressions** | **float** |  | 
**clicks** | **float** |  | 
**expected_clicks** | **float** |  | 
**annotation** | [**AnnotationRef**](AnnotationRef.md) |  | [optional] 

## Example

```python
from flowhunt.models.brand_pulse import BrandPulse

# TODO update the JSON string below
json = "{}"
# create an instance of BrandPulse from a JSON string
brand_pulse_instance = BrandPulse.from_json(json)
# print the JSON string representation of the object
print(BrandPulse.to_json())

# convert the object into a dict
brand_pulse_dict = brand_pulse_instance.to_dict()
# create an instance of BrandPulse from a dict
brand_pulse_from_dict = BrandPulse.from_dict(brand_pulse_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


