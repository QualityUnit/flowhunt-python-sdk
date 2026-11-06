# BingWMTURLSubmissionResponse

Quota captured before and after a successful submission.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**quota_before** | [**BingWMTURLSubmissionQuotaResponse**](BingWMTURLSubmissionQuotaResponse.md) |  | 
**quota_after** | [**BingWMTURLSubmissionQuotaResponse**](BingWMTURLSubmissionQuotaResponse.md) |  | 

## Example

```python
from flowhunt.models.bing_wmturl_submission_response import BingWMTURLSubmissionResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BingWMTURLSubmissionResponse from a JSON string
bing_wmturl_submission_response_instance = BingWMTURLSubmissionResponse.from_json(json)
# print the JSON string representation of the object
print(BingWMTURLSubmissionResponse.to_json())

# convert the object into a dict
bing_wmturl_submission_response_dict = bing_wmturl_submission_response_instance.to_dict()
# create an instance of BingWMTURLSubmissionResponse from a dict
bing_wmturl_submission_response_from_dict = BingWMTURLSubmissionResponse.from_dict(bing_wmturl_submission_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


