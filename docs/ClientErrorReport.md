# ClientErrorReport

A frontend render crash reported by the signed-in user's browser.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**boundary** | **str** | Which error boundary caught the crash. | 
**message** | **str** |  | 
**digest** | **str** |  | [optional] 
**path** | **str** |  | 
**document_lang** | **str** |  | [optional] 
**browser_lang** | **str** |  | [optional] 
**translated** | **bool** | Whether the browser had translated the page. | [optional] [default to False]

## Example

```python
from flowhunt.models.client_error_report import ClientErrorReport

# TODO update the JSON string below
json = "{}"
# create an instance of ClientErrorReport from a JSON string
client_error_report_instance = ClientErrorReport.from_json(json)
# print the JSON string representation of the object
print(ClientErrorReport.to_json())

# convert the object into a dict
client_error_report_dict = client_error_report_instance.to_dict()
# create an instance of ClientErrorReport from a dict
client_error_report_from_dict = ClientErrorReport.from_dict(client_error_report_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


