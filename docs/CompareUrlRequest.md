# CompareUrlRequest

Request body for the Compare-any-URL report.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**prompt_id** | **str** |  | 
**url** | **str** |  | 

## Example

```python
from flowhunt.models.compare_url_request import CompareUrlRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CompareUrlRequest from a JSON string
compare_url_request_instance = CompareUrlRequest.from_json(json)
# print the JSON string representation of the object
print(CompareUrlRequest.to_json())

# convert the object into a dict
compare_url_request_dict = compare_url_request_instance.to_dict()
# create an instance of CompareUrlRequest from a dict
compare_url_request_from_dict = CompareUrlRequest.from_dict(compare_url_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


