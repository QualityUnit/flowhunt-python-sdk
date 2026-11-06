# ContactListResponse

One contact list and how many of its members can still be mailed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**list_id** | **str** |  | 
**name** | **str** |  | 
**created_at** | **datetime** |  | 
**member_count** | **int** |  | 
**unsubscribed_count** | **int** |  | 

## Example

```python
from flowhunt.models.contact_list_response import ContactListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ContactListResponse from a JSON string
contact_list_response_instance = ContactListResponse.from_json(json)
# print the JSON string representation of the object
print(ContactListResponse.to_json())

# convert the object into a dict
contact_list_response_dict = contact_list_response_instance.to_dict()
# create an instance of ContactListResponse from a dict
contact_list_response_from_dict = ContactListResponse.from_dict(contact_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


