# LighthousePageMeasurement

Representative measurements projected into report history.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**categories** | [**LighthouseCategoryScores**](LighthouseCategoryScores.md) |  | 
**metrics** | [**LighthouseMetrics**](LighthouseMetrics.md) |  | 
**field_data** | [**LighthouseFieldData**](LighthouseFieldData.md) |  | 

## Example

```python
from flowhunt.models.lighthouse_page_measurement import LighthousePageMeasurement

# TODO update the JSON string below
json = "{}"
# create an instance of LighthousePageMeasurement from a JSON string
lighthouse_page_measurement_instance = LighthousePageMeasurement.from_json(json)
# print the JSON string representation of the object
print(LighthousePageMeasurement.to_json())

# convert the object into a dict
lighthouse_page_measurement_dict = lighthouse_page_measurement_instance.to_dict()
# create an instance of LighthousePageMeasurement from a dict
lighthouse_page_measurement_from_dict = LighthousePageMeasurement.from_dict(lighthouse_page_measurement_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


