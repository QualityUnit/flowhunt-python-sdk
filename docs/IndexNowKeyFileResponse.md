# IndexNowKeyFileResponse

Whether the domain is actually serving its IndexNow key file.  The fetched body is deliberately absent: the request targets a host the customer named, so echoing the response back would make this a way to read arbitrary content through our network.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** |  | 
**message** | **str** |  | 
**http_status** | **int** |  | [optional] 
**checked_url** | **str** |  | 

## Example

```python
from flowhunt.models.index_now_key_file_response import IndexNowKeyFileResponse

# TODO update the JSON string below
json = "{}"
# create an instance of IndexNowKeyFileResponse from a JSON string
index_now_key_file_response_instance = IndexNowKeyFileResponse.from_json(json)
# print the JSON string representation of the object
print(IndexNowKeyFileResponse.to_json())

# convert the object into a dict
index_now_key_file_response_dict = index_now_key_file_response_instance.to_dict()
# create an instance of IndexNowKeyFileResponse from a dict
index_now_key_file_response_from_dict = IndexNowKeyFileResponse.from_dict(index_now_key_file_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


