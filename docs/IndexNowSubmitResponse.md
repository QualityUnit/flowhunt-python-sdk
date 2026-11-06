# IndexNowSubmitResponse

Human-readable outcome returned by the IndexNow protocol client.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** |  | 
**message** | **str** |  | 

## Example

```python
from flowhunt.models.index_now_submit_response import IndexNowSubmitResponse

# TODO update the JSON string below
json = "{}"
# create an instance of IndexNowSubmitResponse from a JSON string
index_now_submit_response_instance = IndexNowSubmitResponse.from_json(json)
# print the JSON string representation of the object
print(IndexNowSubmitResponse.to_json())

# convert the object into a dict
index_now_submit_response_dict = index_now_submit_response_instance.to_dict()
# create an instance of IndexNowSubmitResponse from a dict
index_now_submit_response_from_dict = IndexNowSubmitResponse.from_dict(index_now_submit_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


