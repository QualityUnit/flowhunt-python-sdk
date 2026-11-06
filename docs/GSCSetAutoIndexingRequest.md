# GSCSetAutoIndexingRequest

The desired automatic-indexing state for the mapped property.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**enabled** | **bool** |  | 

## Example

```python
from flowhunt.models.gsc_set_auto_indexing_request import GSCSetAutoIndexingRequest

# TODO update the JSON string below
json = "{}"
# create an instance of GSCSetAutoIndexingRequest from a JSON string
gsc_set_auto_indexing_request_instance = GSCSetAutoIndexingRequest.from_json(json)
# print the JSON string representation of the object
print(GSCSetAutoIndexingRequest.to_json())

# convert the object into a dict
gsc_set_auto_indexing_request_dict = gsc_set_auto_indexing_request_instance.to_dict()
# create an instance of GSCSetAutoIndexingRequest from a dict
gsc_set_auto_indexing_request_from_dict = GSCSetAutoIndexingRequest.from_dict(gsc_set_auto_indexing_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


