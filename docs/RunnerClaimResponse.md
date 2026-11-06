# RunnerClaimResponse

Payload returned by `POST /v2/runners/{runner_id}/claim` when a task is waiting. When the queue is empty the endpoint returns 204 No Content instead — daemons should treat both as valid (loop, sleep, retry).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**issue_id** | **str** | The issue the runner just claimed. | 
**workspace_id** | **str** |  | 
**project_id** | **str** |  | 
**session_id** | **str** | Flow session id linked to this run. The runner attaches its log and result comments to the same session for a unified timeline. | 
**title** | **str** |  | 
**description** | **str** |  | [optional] 
**user_comment** | **str** | If the user re-opened the issue with focus feedback, the text is surfaced here so the runner&#39;s coding agent can prioritize it. | [optional] 
**task_input** | **str** | Fully composed &#x60;[TASK MODE]&#x60; prompt the dispatcher built. The runner can pass this verbatim to its coding agent (Claude Code, Cursor, Codex) so the prompt shape is consistent with cloud runs. | 
**preferred_harness** | **str** | Server-side harness preference for this issue, resolved at dispatch. When set the daemon must select the matching adapter (claude_code, cursor, codex, other); if that harness is not installed locally the daemon must report the task as failed rather than silently falling back to its default. Null means the resolver couldn&#39;t infer one — the daemon may pick any installed adapter from its &#x60;detected_agents&#x60;. | [optional] 

## Example

```python
from flowhunt.models.runner_claim_response import RunnerClaimResponse

# TODO update the JSON string below
json = "{}"
# create an instance of RunnerClaimResponse from a JSON string
runner_claim_response_instance = RunnerClaimResponse.from_json(json)
# print the JSON string representation of the object
print(RunnerClaimResponse.to_json())

# convert the object into a dict
runner_claim_response_dict = runner_claim_response_instance.to_dict()
# create an instance of RunnerClaimResponse from a dict
runner_claim_response_from_dict = RunnerClaimResponse.from_dict(runner_claim_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


