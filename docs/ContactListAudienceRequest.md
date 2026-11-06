# ContactListAudienceRequest

Every contact on one imported list.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source** | **str** |  | 
**list_id** | **str** |  | 

## Example

```python
from flowhunt.models.contact_list_audience_request import ContactListAudienceRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ContactListAudienceRequest from a JSON string
contact_list_audience_request_instance = ContactListAudienceRequest.from_json(json)
# print the JSON string representation of the object
print(ContactListAudienceRequest.to_json())

# convert the object into a dict
contact_list_audience_request_dict = contact_list_audience_request_instance.to_dict()
# create an instance of ContactListAudienceRequest from a dict
contact_list_audience_request_from_dict = ContactListAudienceRequest.from_dict(contact_list_audience_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


