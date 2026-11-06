# AmICitedImportantEventProfileResponse

Saved markets and alert configuration for one domain.  Never a 404: a domain that has not saved a profile yet returns the empty default (no countries, alerts disabled).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**country_codes** | **List[str]** |  | 
**subdivision_codes** | **List[str]** |  | 
**holiday_types** | **List[str]** |  | 
**alerts_enabled** | **bool** |  | 
**lead_days** | **List[int]** |  | 
**include_curated** | **bool** |  | 
**timezone** | **str** |  | 
**send_hour** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_important_event_profile_response import AmICitedImportantEventProfileResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedImportantEventProfileResponse from a JSON string
am_i_cited_important_event_profile_response_instance = AmICitedImportantEventProfileResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedImportantEventProfileResponse.to_json())

# convert the object into a dict
am_i_cited_important_event_profile_response_dict = am_i_cited_important_event_profile_response_instance.to_dict()
# create an instance of AmICitedImportantEventProfileResponse from a dict
am_i_cited_important_event_profile_response_from_dict = AmICitedImportantEventProfileResponse.from_dict(am_i_cited_important_event_profile_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


