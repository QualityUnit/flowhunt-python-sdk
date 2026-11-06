# ProjectIssueCreate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** | Issue title | 
**description** | **str** | Issue description | [optional] 
**status** | **str** | Issue status | [optional] 
**issue_type** | **str** | Issue type: normal or periodic | [optional] [default to 'normal']
**frequency** | **str** | Frequency for periodic issues (e.g. daily, weekly) | [optional] 
**next_run** | **datetime** | Schedule this issue to run at a specific UTC time. Leave empty to run on the next dispatcher tick. | [optional] 
**tag_ids** | **List[str]** | Tag IDs | [optional] 
**runner_id** | **str** | Pin this issue to a specific local runner. Null ⇒ resolve the target at dispatch time by walking the project&#39;s &#x60;runner_priority&#x60;; cloud is the terminal fallback when nothing is online. A pin is a &#39;try this first&#39; hint — if the pinned runner is offline at dispatch the dispatcher falls back to the priority list, not the cloud. | [optional] 
**preferred_harness** | **str** | Caller override for the coding-agent harness, applied at dispatch. Must be a value of &#x60;RunnerKind&#x60; (claude_code, cursor, codex, other). When set together with &#x60;runner_id&#x60;, the harness must be in that runner&#39;s &#x60;detected_agents&#x60; list — otherwise the request is rejected at create time. Null ⇒ the dispatcher uses the resolved runner&#39;s priority-entry harness, falling back to the runner&#39;s first declared adapter (&#x60;detected_agents[0]&#x60;). | [optional] 
**defer_dispatch** | **bool** | Suppress the immediate dispatch kick on create. Set this when the client will upload attachments right after creation: the issue is dispatched only once the client calls the dispatch endpoint, so the agent&#39;s prompt includes the attachments rather than racing them. The 60s beat still dispatches as a safety net if the trigger call never arrives. | [optional] [default to False]

## Example

```python
from flowhunt.models.project_issue_create import ProjectIssueCreate

# TODO update the JSON string below
json = "{}"
# create an instance of ProjectIssueCreate from a JSON string
project_issue_create_instance = ProjectIssueCreate.from_json(json)
# print the JSON string representation of the object
print(ProjectIssueCreate.to_json())

# convert the object into a dict
project_issue_create_dict = project_issue_create_instance.to_dict()
# create an instance of ProjectIssueCreate from a dict
project_issue_create_from_dict = ProjectIssueCreate.from_dict(project_issue_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


