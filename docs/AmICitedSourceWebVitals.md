# AmICitedSourceWebVitals

CrUX p75 Web Vitals for one source/competitor row (null when unmeasured).  Present only when the URL (or the domain's homepage) has a stored ``success`` CrUX record; ``None`` on the row otherwise so the UI hides the Web Vitals cells rather than showing empty squares.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**lcp_p75_ms** | **int** |  | [optional] 
**inp_p75_ms** | **int** |  | [optional] 
**cls_p75** | **float** |  | [optional] 
**fcp_p75_ms** | **int** |  | [optional] 
**ttfb_p75_ms** | **int** |  | [optional] 
**score** | **float** |  | [optional] 
**core_web_vitals_pass** | **bool** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_source_web_vitals import AmICitedSourceWebVitals

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSourceWebVitals from a JSON string
am_i_cited_source_web_vitals_instance = AmICitedSourceWebVitals.from_json(json)
# print the JSON string representation of the object
print(AmICitedSourceWebVitals.to_json())

# convert the object into a dict
am_i_cited_source_web_vitals_dict = am_i_cited_source_web_vitals_instance.to_dict()
# create an instance of AmICitedSourceWebVitals from a dict
am_i_cited_source_web_vitals_from_dict = AmICitedSourceWebVitals.from_dict(am_i_cited_source_web_vitals_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


