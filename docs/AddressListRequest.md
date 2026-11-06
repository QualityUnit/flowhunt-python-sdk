# AddressListRequest

A pasted or uploaded list of addresses, or a CSV with an email column.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**addresses** | **str** |  | 

## Example

```python
from flowhunt.models.address_list_request import AddressListRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AddressListRequest from a JSON string
address_list_request_instance = AddressListRequest.from_json(json)
# print the JSON string representation of the object
print(AddressListRequest.to_json())

# convert the object into a dict
address_list_request_dict = address_list_request_instance.to_dict()
# create an instance of AddressListRequest from a dict
address_list_request_from_dict = AddressListRequest.from_dict(address_list_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


