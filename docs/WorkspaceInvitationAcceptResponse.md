# WorkspaceInvitationAcceptResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** | Workspace the user now belongs to | 

## Example

```python
from flowhunt.models.workspace_invitation_accept_response import WorkspaceInvitationAcceptResponse

# TODO update the JSON string below
json = "{}"
# create an instance of WorkspaceInvitationAcceptResponse from a JSON string
workspace_invitation_accept_response_instance = WorkspaceInvitationAcceptResponse.from_json(json)
# print the JSON string representation of the object
print(WorkspaceInvitationAcceptResponse.to_json())

# convert the object into a dict
workspace_invitation_accept_response_dict = workspace_invitation_accept_response_instance.to_dict()
# create an instance of WorkspaceInvitationAcceptResponse from a dict
workspace_invitation_accept_response_from_dict = WorkspaceInvitationAcceptResponse.from_dict(workspace_invitation_accept_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


