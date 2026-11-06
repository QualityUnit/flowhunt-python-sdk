# SendRecipientResponse

Someone a send reaches.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**email** | **str** |  | 
**name** | **str** |  | 

## Example

```python
from flowhunt.models.send_recipient_response import SendRecipientResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SendRecipientResponse from a JSON string
send_recipient_response_instance = SendRecipientResponse.from_json(json)
# print the JSON string representation of the object
print(SendRecipientResponse.to_json())

# convert the object into a dict
send_recipient_response_dict = send_recipient_response_instance.to_dict()
# create an instance of SendRecipientResponse from a dict
send_recipient_response_from_dict = SendRecipientResponse.from_dict(send_recipient_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


