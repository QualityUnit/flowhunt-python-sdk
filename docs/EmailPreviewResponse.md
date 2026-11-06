# EmailPreviewResponse

Exactly what a recipient would receive, without sending it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**from_email** | **str** |  | 
**to_emails** | **List[str]** |  | [optional] [default to []]
**cc_emails** | **List[str]** |  | [optional] [default to []]
**subject** | **str** |  | 
**html** | **str** |  | 
**item_count** | **int** |  | [optional] [default to 0]
**would_send** | **bool** |  | [optional] [default to True]

## Example

```python
from flowhunt.models.email_preview_response import EmailPreviewResponse

# TODO update the JSON string below
json = "{}"
# create an instance of EmailPreviewResponse from a JSON string
email_preview_response_instance = EmailPreviewResponse.from_json(json)
# print the JSON string representation of the object
print(EmailPreviewResponse.to_json())

# convert the object into a dict
email_preview_response_dict = email_preview_response_instance.to_dict()
# create an instance of EmailPreviewResponse from a dict
email_preview_response_from_dict = EmailPreviewResponse.from_dict(email_preview_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


