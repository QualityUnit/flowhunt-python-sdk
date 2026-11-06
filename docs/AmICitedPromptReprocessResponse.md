# AmICitedPromptReprocessResponse

Acknowledges an on-demand prompt reprocess request.  ``status`` is ``\"queued\"`` when a full reprocess was enqueued, or ``\"already_processing\"`` when a run was already in flight (a no-op).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** |  | 
**prompt_id** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_prompt_reprocess_response import AmICitedPromptReprocessResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptReprocessResponse from a JSON string
am_i_cited_prompt_reprocess_response_instance = AmICitedPromptReprocessResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptReprocessResponse.to_json())

# convert the object into a dict
am_i_cited_prompt_reprocess_response_dict = am_i_cited_prompt_reprocess_response_instance.to_dict()
# create an instance of AmICitedPromptReprocessResponse from a dict
am_i_cited_prompt_reprocess_response_from_dict = AmICitedPromptReprocessResponse.from_dict(am_i_cited_prompt_reprocess_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


