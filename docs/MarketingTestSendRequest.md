# MarketingTestSendRequest

A composed campaign mailed to one test address, nobody else.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** |  | 
**product** | **str** |  | [optional] [default to 'S']
**blocks** | [**List[CampaignBlock]**](CampaignBlock.md) |  | 
**test_email** | **str** |  | 

## Example

```python
from flowhunt.models.marketing_test_send_request import MarketingTestSendRequest

# TODO update the JSON string below
json = "{}"
# create an instance of MarketingTestSendRequest from a JSON string
marketing_test_send_request_instance = MarketingTestSendRequest.from_json(json)
# print the JSON string representation of the object
print(MarketingTestSendRequest.to_json())

# convert the object into a dict
marketing_test_send_request_dict = marketing_test_send_request_instance.to_dict()
# create an instance of MarketingTestSendRequest from a dict
marketing_test_send_request_from_dict = MarketingTestSendRequest.from_dict(marketing_test_send_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


