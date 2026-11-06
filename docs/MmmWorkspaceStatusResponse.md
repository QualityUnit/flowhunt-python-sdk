# MmmWorkspaceStatusResponse

Represent MmmWorkspaceStatusResponse values.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**models** | [**List[MmmModelSummaryResponse]**](MmmModelSummaryResponse.md) |  | 

## Example

```python
from flowhunt.models.mmm_workspace_status_response import MmmWorkspaceStatusResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MmmWorkspaceStatusResponse from a JSON string
mmm_workspace_status_response_instance = MmmWorkspaceStatusResponse.from_json(json)
# print the JSON string representation of the object
print(MmmWorkspaceStatusResponse.to_json())

# convert the object into a dict
mmm_workspace_status_response_dict = mmm_workspace_status_response_instance.to_dict()
# create an instance of MmmWorkspaceStatusResponse from a dict
mmm_workspace_status_response_from_dict = MmmWorkspaceStatusResponse.from_dict(mmm_workspace_status_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


