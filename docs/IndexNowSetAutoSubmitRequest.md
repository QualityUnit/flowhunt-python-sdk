# IndexNowSetAutoSubmitRequest

The desired automatic-submission state.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**enabled** | **bool** |  | 

## Example

```python
from flowhunt.models.index_now_set_auto_submit_request import IndexNowSetAutoSubmitRequest

# TODO update the JSON string below
json = "{}"
# create an instance of IndexNowSetAutoSubmitRequest from a JSON string
index_now_set_auto_submit_request_instance = IndexNowSetAutoSubmitRequest.from_json(json)
# print the JSON string representation of the object
print(IndexNowSetAutoSubmitRequest.to_json())

# convert the object into a dict
index_now_set_auto_submit_request_dict = index_now_set_auto_submit_request_instance.to_dict()
# create an instance of IndexNowSetAutoSubmitRequest from a dict
index_now_set_auto_submit_request_from_dict = IndexNowSetAutoSubmitRequest.from_dict(index_now_set_auto_submit_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


