# BacklinkIdsResponse

The ids matching a filter, up to the bulk ceiling, and the full count.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backlink_ids** | **List[str]** |  | 
**total** | **int** |  | 

## Example

```python
from flowhunt.models.backlink_ids_response import BacklinkIdsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BacklinkIdsResponse from a JSON string
backlink_ids_response_instance = BacklinkIdsResponse.from_json(json)
# print the JSON string representation of the object
print(BacklinkIdsResponse.to_json())

# convert the object into a dict
backlink_ids_response_dict = backlink_ids_response_instance.to_dict()
# create an instance of BacklinkIdsResponse from a dict
backlink_ids_response_from_dict = BacklinkIdsResponse.from_dict(backlink_ids_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


