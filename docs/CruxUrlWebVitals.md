# CruxUrlWebVitals

One URL's p75 metrics plus the derived score and pass verdict.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**lcp_p75_ms** | **int** |  | [optional] 
**inp_p75_ms** | **int** |  | [optional] 
**cls_p75** | **float** |  | [optional] 
**fcp_p75_ms** | **int** |  | [optional] 
**ttfb_p75_ms** | **int** |  | [optional] 
**lcp_softnav_p75_ms** | **int** |  | [optional] 
**inp_softnav_p75_ms** | **int** |  | [optional] 
**cls_softnav_p75** | **float** |  | [optional] 
**score** | **float** |  | [optional] 
**core_web_vitals_pass** | **bool** |  | [optional] 

## Example

```python
from flowhunt.models.crux_url_web_vitals import CruxUrlWebVitals

# TODO update the JSON string below
json = "{}"
# create an instance of CruxUrlWebVitals from a JSON string
crux_url_web_vitals_instance = CruxUrlWebVitals.from_json(json)
# print the JSON string representation of the object
print(CruxUrlWebVitals.to_json())

# convert the object into a dict
crux_url_web_vitals_dict = crux_url_web_vitals_instance.to_dict()
# create an instance of CruxUrlWebVitals from a dict
crux_url_web_vitals_from_dict = CruxUrlWebVitals.from_dict(crux_url_web_vitals_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


