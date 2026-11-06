# LinkedInReportWindowResponse

Carry an inclusive report window boundary pair.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start** | **date** |  | 
**end** | **date** |  | 

## Example

```python
from flowhunt.models.linked_in_report_window_response import LinkedInReportWindowResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInReportWindowResponse from a JSON string
linked_in_report_window_response_instance = LinkedInReportWindowResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInReportWindowResponse.to_json())

# convert the object into a dict
linked_in_report_window_response_dict = linked_in_report_window_response_instance.to_dict()
# create an instance of LinkedInReportWindowResponse from a dict
linked_in_report_window_response_from_dict = LinkedInReportWindowResponse.from_dict(linked_in_report_window_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


