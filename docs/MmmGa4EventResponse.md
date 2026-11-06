# MmmGa4EventResponse

A cleaned GA4 event name a domain recorded, with its count and dates.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**event_name** | **str** |  | 
**events** | **int** |  | 
**first_date** | **date** |  | 
**last_date** | **date** |  | 

## Example

```python
from flowhunt.models.mmm_ga4_event_response import MmmGa4EventResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MmmGa4EventResponse from a JSON string
mmm_ga4_event_response_instance = MmmGa4EventResponse.from_json(json)
# print the JSON string representation of the object
print(MmmGa4EventResponse.to_json())

# convert the object into a dict
mmm_ga4_event_response_dict = mmm_ga4_event_response_instance.to_dict()
# create an instance of MmmGa4EventResponse from a dict
mmm_ga4_event_response_from_dict = MmmGa4EventResponse.from_dict(mmm_ga4_event_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


