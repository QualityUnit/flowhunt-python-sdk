# LinkedInFilterOptionResponse

One LinkedIn campaign-group ID and its display name.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**name** | **str** |  | 

## Example

```python
from flowhunt.models.linked_in_filter_option_response import LinkedInFilterOptionResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInFilterOptionResponse from a JSON string
linked_in_filter_option_response_instance = LinkedInFilterOptionResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInFilterOptionResponse.to_json())

# convert the object into a dict
linked_in_filter_option_response_dict = linked_in_filter_option_response_instance.to_dict()
# create an instance of LinkedInFilterOptionResponse from a dict
linked_in_filter_option_response_from_dict = LinkedInFilterOptionResponse.from_dict(linked_in_filter_option_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


