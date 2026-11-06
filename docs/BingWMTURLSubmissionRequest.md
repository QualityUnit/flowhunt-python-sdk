# BingWMTURLSubmissionRequest

One URL submission for the mapped Bing site.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**url** | **str** |  | 

## Example

```python
from flowhunt.models.bing_wmturl_submission_request import BingWMTURLSubmissionRequest

# TODO update the JSON string below
json = "{}"
# create an instance of BingWMTURLSubmissionRequest from a JSON string
bing_wmturl_submission_request_instance = BingWMTURLSubmissionRequest.from_json(json)
# print the JSON string representation of the object
print(BingWMTURLSubmissionRequest.to_json())

# convert the object into a dict
bing_wmturl_submission_request_dict = bing_wmturl_submission_request_instance.to_dict()
# create an instance of BingWMTURLSubmissionRequest from a dict
bing_wmturl_submission_request_from_dict = BingWMTURLSubmissionRequest.from_dict(bing_wmturl_submission_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


