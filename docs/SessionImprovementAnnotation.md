# SessionImprovementAnnotation

One \"the agent should have done X instead\" note left on a session.  Appended when a user asks to improve the responsible agent's prompt from this conversation (issue #6570). Kept on the session so a flagged conversation stays flagged for later audits — including when the suggester returned nothing and no prompt was ever applied.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**annotation** | **str** |  | 
**user_id** | **str** |  | 
**created_at** | **datetime** |  | 
**applied_version_nr** | **int** |  | [optional] 
**applied_agent_id** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.session_improvement_annotation import SessionImprovementAnnotation

# TODO update the JSON string below
json = "{}"
# create an instance of SessionImprovementAnnotation from a JSON string
session_improvement_annotation_instance = SessionImprovementAnnotation.from_json(json)
# print the JSON string representation of the object
print(SessionImprovementAnnotation.to_json())

# convert the object into a dict
session_improvement_annotation_dict = session_improvement_annotation_instance.to_dict()
# create an instance of SessionImprovementAnnotation from a dict
session_improvement_annotation_from_dict = SessionImprovementAnnotation.from_dict(session_improvement_annotation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


