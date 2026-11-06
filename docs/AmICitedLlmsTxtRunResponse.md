# AmICitedLlmsTxtRunResponse

A free llms.txt generation — the same shape while running and once done.  ``content`` is the file itself, already stripped of the markdown fence the flow wraps it in, so the client can copy or download it verbatim. ``activity`` is the agent's tool calls so far, filled only while running.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **str** |  | 
**workspace_id** | **str** |  | 
**target** | **str** |  | 
**status** | **str** |  | 
**activity** | [**List[LlmsTxtActivitySchema]**](LlmsTxtActivitySchema.md) |  | [optional] 
**content** | **str** |  | [optional] 
**error** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_llms_txt_run_response import AmICitedLlmsTxtRunResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedLlmsTxtRunResponse from a JSON string
am_i_cited_llms_txt_run_response_instance = AmICitedLlmsTxtRunResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedLlmsTxtRunResponse.to_json())

# convert the object into a dict
am_i_cited_llms_txt_run_response_dict = am_i_cited_llms_txt_run_response_instance.to_dict()
# create an instance of AmICitedLlmsTxtRunResponse from a dict
am_i_cited_llms_txt_run_response_from_dict = AmICitedLlmsTxtRunResponse.from_dict(am_i_cited_llms_txt_run_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


