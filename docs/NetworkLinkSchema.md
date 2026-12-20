# NetworkLinkSchema

Links one domain of the network gives another.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source** | **str** |  | 
**target** | **str** |  | 
**backlinks** | **int** |  | 
**nofollow** | **int** |  | [optional] [default to 0]
**first_seen** | **date** |  | [optional] 
**reciprocal** | **bool** | The target links back to the source | 

## Example

```python
from flowhunt.models.network_link_schema import NetworkLinkSchema

# TODO update the JSON string below
json = "{}"
# create an instance of NetworkLinkSchema from a JSON string
network_link_schema_instance = NetworkLinkSchema.from_json(json)
# print the JSON string representation of the object
print(NetworkLinkSchema.to_json())

# convert the object into a dict
network_link_schema_dict = network_link_schema_instance.to_dict()
# create an instance of NetworkLinkSchema from a dict
network_link_schema_from_dict = NetworkLinkSchema.from_dict(network_link_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


