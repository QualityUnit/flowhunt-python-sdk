# LinkTargetListResponse

The domain's priority pages.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**targets** | [**List[LinkTargetSchema]**](LinkTargetSchema.md) |  | 
**pacing_window_days** | **int** |  | 

## Example

```python
from flowhunt.models.link_target_list_response import LinkTargetListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkTargetListResponse from a JSON string
link_target_list_response_instance = LinkTargetListResponse.from_json(json)
# print the JSON string representation of the object
print(LinkTargetListResponse.to_json())

# convert the object into a dict
link_target_list_response_dict = link_target_list_response_instance.to_dict()
# create an instance of LinkTargetListResponse from a dict
link_target_list_response_from_dict = LinkTargetListResponse.from_dict(link_target_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


