# AmICitedImportantEventProfileUpdateRequest

Saved markets and alert configuration for one domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**country_codes** | **List[str]** |  | [optional] 
**subdivision_codes** | **List[str]** |  | [optional] 
**holiday_types** | **List[str]** |  | [optional] 
**alerts_enabled** | **bool** |  | [optional] [default to False]
**lead_days** | **List[int]** |  | [optional] 
**include_curated** | **bool** |  | [optional] [default to True]
**timezone** | **str** |  | [optional] [default to 'Europe/Bratislava']
**send_hour** | **int** |  | [optional] [default to 9]

## Example

```python
from flowhunt.models.am_i_cited_important_event_profile_update_request import AmICitedImportantEventProfileUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedImportantEventProfileUpdateRequest from a JSON string
am_i_cited_important_event_profile_update_request_instance = AmICitedImportantEventProfileUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedImportantEventProfileUpdateRequest.to_json())

# convert the object into a dict
am_i_cited_important_event_profile_update_request_dict = am_i_cited_important_event_profile_update_request_instance.to_dict()
# create an instance of AmICitedImportantEventProfileUpdateRequest from a dict
am_i_cited_important_event_profile_update_request_from_dict = AmICitedImportantEventProfileUpdateRequest.from_dict(am_i_cited_important_event_profile_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


