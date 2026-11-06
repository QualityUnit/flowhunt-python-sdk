# SendAudiencePreviewRequest

The audience to check before sending.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**audience** | [**Audience**](Audience.md) |  | 

## Example

```python
from flowhunt.models.send_audience_preview_request import SendAudiencePreviewRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SendAudiencePreviewRequest from a JSON string
send_audience_preview_request_instance = SendAudiencePreviewRequest.from_json(json)
# print the JSON string representation of the object
print(SendAudiencePreviewRequest.to_json())

# convert the object into a dict
send_audience_preview_request_dict = send_audience_preview_request_instance.to_dict()
# create an instance of SendAudiencePreviewRequest from a dict
send_audience_preview_request_from_dict = SendAudiencePreviewRequest.from_dict(send_audience_preview_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


