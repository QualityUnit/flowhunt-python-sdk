# MarketingAudienceRequest

Which audience a composed message is aimed at.  Exactly one target: a workspace (fans out to its configured recipients on the workspace's own cadence) or a person (their personal 24h digest).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target_workspace_id** | **str** |  | [optional] 
**target_user_id** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.marketing_audience_request import MarketingAudienceRequest

# TODO update the JSON string below
json = "{}"
# create an instance of MarketingAudienceRequest from a JSON string
marketing_audience_request_instance = MarketingAudienceRequest.from_json(json)
# print the JSON string representation of the object
print(MarketingAudienceRequest.to_json())

# convert the object into a dict
marketing_audience_request_dict = marketing_audience_request_instance.to_dict()
# create an instance of MarketingAudienceRequest from a dict
marketing_audience_request_from_dict = MarketingAudienceRequest.from_dict(marketing_audience_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


