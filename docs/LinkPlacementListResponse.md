# LinkPlacementListResponse

One page of placements.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**placements** | [**List[LinkPlacementSchema]**](LinkPlacementSchema.md) |  | [optional] 
**total** | **int** |  | [optional] [default to 0]
**page** | **int** |  | [optional] [default to 1]
**page_size** | **int** |  | [optional] [default to 50]

## Example

```python
from flowhunt.models.link_placement_list_response import LinkPlacementListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkPlacementListResponse from a JSON string
link_placement_list_response_instance = LinkPlacementListResponse.from_json(json)
# print the JSON string representation of the object
print(LinkPlacementListResponse.to_json())

# convert the object into a dict
link_placement_list_response_dict = link_placement_list_response_instance.to_dict()
# create an instance of LinkPlacementListResponse from a dict
link_placement_list_response_from_dict = LinkPlacementListResponse.from_dict(link_placement_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


