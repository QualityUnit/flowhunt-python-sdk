# ZendeskKBLocalesResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**default_locale** | **str** |  | [optional] 
**locales** | **List[str]** |  | [optional] [default to []]

## Example

```python
from flowhunt.models.zendesk_kb_locales_response import ZendeskKBLocalesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ZendeskKBLocalesResponse from a JSON string
zendesk_kb_locales_response_instance = ZendeskKBLocalesResponse.from_json(json)
# print the JSON string representation of the object
print(ZendeskKBLocalesResponse.to_json())

# convert the object into a dict
zendesk_kb_locales_response_dict = zendesk_kb_locales_response_instance.to_dict()
# create an instance of ZendeskKBLocalesResponse from a dict
zendesk_kb_locales_response_from_dict = ZendeskKBLocalesResponse.from_dict(zendesk_kb_locales_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


