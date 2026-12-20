# WorkspaceInvitationResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**invitation_id** | **str** | Invitation ID | 
**workspace_id** | **str** | Workspace ID | 
**workspace_name** | **str** | Name of the workspace | 
**kind** | [**WorkspaceInvitationKind**](WorkspaceInvitationKind.md) | member: join the workspace; ownership: become its owner | 
**role** | [**Role**](Role.md) | Role granted on acceptance (O for ownership invitations) | 
**invitee_user_id** | **str** | Invited user ID | 
**invitee_email** | **str** | Email of the invited user | 
**invitee_name** | **str** | Name of the invited user | [optional] 
**invited_by_name** | **str** | Name of the inviter | [optional] 
**invited_by_email** | **str** | Email of the inviter | [optional] 
**created_at** | **str** | When the invitation was sent | 
**expires_at** | **str** | When the invitation expires | 
**expired** | **bool** | Whether the invitation has expired | 

## Example

```python
from flowhunt.models.workspace_invitation_response import WorkspaceInvitationResponse

# TODO update the JSON string below
json = "{}"
# create an instance of WorkspaceInvitationResponse from a JSON string
workspace_invitation_response_instance = WorkspaceInvitationResponse.from_json(json)
# print the JSON string representation of the object
print(WorkspaceInvitationResponse.to_json())

# convert the object into a dict
workspace_invitation_response_dict = workspace_invitation_response_instance.to_dict()
# create an instance of WorkspaceInvitationResponse from a dict
workspace_invitation_response_from_dict = WorkspaceInvitationResponse.from_dict(workspace_invitation_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


