# LinkTargetUpdateRequest

Changes to a priority page; omitted fields stay as they are.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**priority** | [**LinkTargetPriority**](LinkTargetPriority.md) |  | [optional] 
**target_links** | **int** |  | [optional] 
**max_new_links_per_month** | **int** |  | [optional] 
**note** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.link_target_update_request import LinkTargetUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of LinkTargetUpdateRequest from a JSON string
link_target_update_request_instance = LinkTargetUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(LinkTargetUpdateRequest.to_json())

# convert the object into a dict
link_target_update_request_dict = link_target_update_request_instance.to_dict()
# create an instance of LinkTargetUpdateRequest from a dict
link_target_update_request_from_dict = LinkTargetUpdateRequest.from_dict(link_target_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


