# IndexNowScopedRequest

Workspace and domain scope shared by IndexNow operations.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 

## Example

```python
from flowhunt.models.index_now_scoped_request import IndexNowScopedRequest

# TODO update the JSON string below
json = "{}"
# create an instance of IndexNowScopedRequest from a JSON string
index_now_scoped_request_instance = IndexNowScopedRequest.from_json(json)
# print the JSON string representation of the object
print(IndexNowScopedRequest.to_json())

# convert the object into a dict
index_now_scoped_request_dict = index_now_scoped_request_instance.to_dict()
# create an instance of IndexNowScopedRequest from a dict
index_now_scoped_request_from_dict = IndexNowScopedRequest.from_dict(index_now_scoped_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


