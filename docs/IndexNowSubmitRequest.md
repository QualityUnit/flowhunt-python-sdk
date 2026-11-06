# IndexNowSubmitRequest

One bounded batch of URLs to submit to IndexNow.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**urls** | **List[str]** |  | 

## Example

```python
from flowhunt.models.index_now_submit_request import IndexNowSubmitRequest

# TODO update the JSON string below
json = "{}"
# create an instance of IndexNowSubmitRequest from a JSON string
index_now_submit_request_instance = IndexNowSubmitRequest.from_json(json)
# print the JSON string representation of the object
print(IndexNowSubmitRequest.to_json())

# convert the object into a dict
index_now_submit_request_dict = index_now_submit_request_instance.to_dict()
# create an instance of IndexNowSubmitRequest from a dict
index_now_submit_request_from_dict = IndexNowSubmitRequest.from_dict(index_now_submit_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


