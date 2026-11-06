# BingWMTBatchURLSubmissionRequest

One bounded URL submission batch for the mapped Bing site.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**urls** | **List[str]** |  | 

## Example

```python
from flowhunt.models.bing_wmt_batch_url_submission_request import BingWMTBatchURLSubmissionRequest

# TODO update the JSON string below
json = "{}"
# create an instance of BingWMTBatchURLSubmissionRequest from a JSON string
bing_wmt_batch_url_submission_request_instance = BingWMTBatchURLSubmissionRequest.from_json(json)
# print the JSON string representation of the object
print(BingWMTBatchURLSubmissionRequest.to_json())

# convert the object into a dict
bing_wmt_batch_url_submission_request_dict = bing_wmt_batch_url_submission_request_instance.to_dict()
# create an instance of BingWMTBatchURLSubmissionRequest from a dict
bing_wmt_batch_url_submission_request_from_dict = BingWMTBatchURLSubmissionRequest.from_dict(bing_wmt_batch_url_submission_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


