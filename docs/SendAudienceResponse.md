# SendAudienceResponse

Who a send reaches and who it leaves out. Lists are capped, counts are not.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**eligible** | [**List[SendRecipientResponse]**](SendRecipientResponse.md) |  | [optional] [default to []]
**skipped** | [**List[SendSkippedResponse]**](SendSkippedResponse.md) |  | [optional] [default to []]
**eligible_count** | **int** |  | [optional] [default to 0]
**skipped_count** | **int** |  | [optional] [default to 0]

## Example

```python
from flowhunt.models.send_audience_response import SendAudienceResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SendAudienceResponse from a JSON string
send_audience_response_instance = SendAudienceResponse.from_json(json)
# print the JSON string representation of the object
print(SendAudienceResponse.to_json())

# convert the object into a dict
send_audience_response_dict = send_audience_response_instance.to_dict()
# create an instance of SendAudienceResponse from a dict
send_audience_response_from_dict = SendAudienceResponse.from_dict(send_audience_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


