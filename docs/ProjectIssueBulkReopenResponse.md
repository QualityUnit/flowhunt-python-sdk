# ProjectIssueBulkReopenResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reopened** | **int** | Number of issues reopened by the bulk operation | 

## Example

```python
from flowhunt.models.project_issue_bulk_reopen_response import ProjectIssueBulkReopenResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ProjectIssueBulkReopenResponse from a JSON string
project_issue_bulk_reopen_response_instance = ProjectIssueBulkReopenResponse.from_json(json)
# print the JSON string representation of the object
print(ProjectIssueBulkReopenResponse.to_json())

# convert the object into a dict
project_issue_bulk_reopen_response_dict = project_issue_bulk_reopen_response_instance.to_dict()
# create an instance of ProjectIssueBulkReopenResponse from a dict
project_issue_bulk_reopen_response_from_dict = ProjectIssueBulkReopenResponse.from_dict(project_issue_bulk_reopen_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


