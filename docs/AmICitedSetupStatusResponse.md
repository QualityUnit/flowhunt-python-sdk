# AmICitedSetupStatusResponse

First-run \"account setup\" state for a workspace's AmICited section.  ``setting_up`` is True while the first-time user's prompts are still being scraped and no AI response has landed yet; the frontend shows a setup animation until it flips False (first response, or all prompts settled).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**setting_up** | **bool** |  | 
**has_first_response** | **bool** |  | 
**prompts_total** | **int** |  | 
**prompts_in_flight** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_setup_status_response import AmICitedSetupStatusResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSetupStatusResponse from a JSON string
am_i_cited_setup_status_response_instance = AmICitedSetupStatusResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedSetupStatusResponse.to_json())

# convert the object into a dict
am_i_cited_setup_status_response_dict = am_i_cited_setup_status_response_instance.to_dict()
# create an instance of AmICitedSetupStatusResponse from a dict
am_i_cited_setup_status_response_from_dict = AmICitedSetupStatusResponse.from_dict(am_i_cited_setup_status_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


