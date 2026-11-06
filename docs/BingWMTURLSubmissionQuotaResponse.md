# BingWMTURLSubmissionQuotaResponse

Remaining Bing daily and monthly URL submission quota.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**daily_quota** | **int** |  | [optional] 
**monthly_quota** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.bing_wmturl_submission_quota_response import BingWMTURLSubmissionQuotaResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BingWMTURLSubmissionQuotaResponse from a JSON string
bing_wmturl_submission_quota_response_instance = BingWMTURLSubmissionQuotaResponse.from_json(json)
# print the JSON string representation of the object
print(BingWMTURLSubmissionQuotaResponse.to_json())

# convert the object into a dict
bing_wmturl_submission_quota_response_dict = bing_wmturl_submission_quota_response_instance.to_dict()
# create an instance of BingWMTURLSubmissionQuotaResponse from a dict
bing_wmturl_submission_quota_response_from_dict = BingWMTURLSubmissionQuotaResponse.from_dict(bing_wmturl_submission_quota_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


