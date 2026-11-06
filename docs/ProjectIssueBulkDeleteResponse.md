# ProjectIssueBulkDeleteResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**deleted** | **int** | Number of issues deleted by the bulk operation | 

## Example

```python
from flowhunt.models.project_issue_bulk_delete_response import ProjectIssueBulkDeleteResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ProjectIssueBulkDeleteResponse from a JSON string
project_issue_bulk_delete_response_instance = ProjectIssueBulkDeleteResponse.from_json(json)
# print the JSON string representation of the object
print(ProjectIssueBulkDeleteResponse.to_json())

# convert the object into a dict
project_issue_bulk_delete_response_dict = project_issue_bulk_delete_response_instance.to_dict()
# create an instance of ProjectIssueBulkDeleteResponse from a dict
project_issue_bulk_delete_response_from_dict = ProjectIssueBulkDeleteResponse.from_dict(project_issue_bulk_delete_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


