# MmmGa4EventListResponse

The GA4 event names a domain recorded in a window, most frequent first.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[MmmGa4EventResponse]**](MmmGa4EventResponse.md) |  | 
**count** | **int** |  | 

## Example

```python
from flowhunt.models.mmm_ga4_event_list_response import MmmGa4EventListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MmmGa4EventListResponse from a JSON string
mmm_ga4_event_list_response_instance = MmmGa4EventListResponse.from_json(json)
# print the JSON string representation of the object
print(MmmGa4EventListResponse.to_json())

# convert the object into a dict
mmm_ga4_event_list_response_dict = mmm_ga4_event_list_response_instance.to_dict()
# create an instance of MmmGa4EventListResponse from a dict
mmm_ga4_event_list_response_from_dict = MmmGa4EventListResponse.from_dict(mmm_ga4_event_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


