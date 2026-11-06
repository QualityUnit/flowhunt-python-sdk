# CruxUrlWebVitalsResponse

Field data for one URL; ``metrics`` is null when CrUX has none at all.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**coverage** | **str** |  | 
**metrics** | [**CruxUrlWebVitals**](CruxUrlWebVitals.md) |  | [optional] 

## Example

```python
from flowhunt.models.crux_url_web_vitals_response import CruxUrlWebVitalsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CruxUrlWebVitalsResponse from a JSON string
crux_url_web_vitals_response_instance = CruxUrlWebVitalsResponse.from_json(json)
# print the JSON string representation of the object
print(CruxUrlWebVitalsResponse.to_json())

# convert the object into a dict
crux_url_web_vitals_response_dict = crux_url_web_vitals_response_instance.to_dict()
# create an instance of CruxUrlWebVitalsResponse from a dict
crux_url_web_vitals_response_from_dict = CruxUrlWebVitalsResponse.from_dict(crux_url_web_vitals_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


