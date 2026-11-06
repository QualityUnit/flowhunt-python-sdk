# LinkedInFilterOptionsResponse

LinkedIn campaign groups, with the shared empty ad-set field.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**campaigns** | [**List[LinkedInFilterOptionResponse]**](LinkedInFilterOptionResponse.md) |  | 
**adsets** | [**List[LinkedInFilterOptionResponse]**](LinkedInFilterOptionResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.linked_in_filter_options_response import LinkedInFilterOptionsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInFilterOptionsResponse from a JSON string
linked_in_filter_options_response_instance = LinkedInFilterOptionsResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInFilterOptionsResponse.to_json())

# convert the object into a dict
linked_in_filter_options_response_dict = linked_in_filter_options_response_instance.to_dict()
# create an instance of LinkedInFilterOptionsResponse from a dict
linked_in_filter_options_response_from_dict = LinkedInFilterOptionsResponse.from_dict(linked_in_filter_options_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


