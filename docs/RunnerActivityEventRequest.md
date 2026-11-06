# RunnerActivityEventRequest

Activity event streamed by the local runner daemon to `/event`.  A `tool` event maps to a `v3_tool_call_end` flow_event and a `thinking` event to an `agent_cot` flow_event, so the Runs-tab timeline/transcript render local-runner activity the same way it renders cloud runs.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | **str** | Activity kind: &#x60;tool&#x60; (a tool call) or &#x60;thinking&#x60; (reasoning). | 
**tool** | **str** | Tool name for a &#x60;tool&#x60; event (e.g. &#x60;Read&#x60;, &#x60;Bash&#x60;). | [optional] 
**detail** | **str** | Short tool-input summary for a &#x60;tool&#x60; event (path/command/url). | [optional] 
**text** | **str** | Reasoning text for a &#x60;thinking&#x60; event. | [optional] 

## Example

```python
from flowhunt.models.runner_activity_event_request import RunnerActivityEventRequest

# TODO update the JSON string below
json = "{}"
# create an instance of RunnerActivityEventRequest from a JSON string
runner_activity_event_request_instance = RunnerActivityEventRequest.from_json(json)
# print the JSON string representation of the object
print(RunnerActivityEventRequest.to_json())

# convert the object into a dict
runner_activity_event_request_dict = runner_activity_event_request_instance.to_dict()
# create an instance of RunnerActivityEventRequest from a dict
runner_activity_event_request_from_dict = RunnerActivityEventRequest.from_dict(runner_activity_event_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


