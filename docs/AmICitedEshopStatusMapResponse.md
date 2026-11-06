# AmICitedEshopStatusMapResponse

One mapped order status.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **str** |  | 
**order_status_raw** | **str** |  | 
**order_state** | **str** |  | 
**is_cancelled** | **bool** |  | 
**counts_as_realized_revenue** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_status_map_response import AmICitedEshopStatusMapResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopStatusMapResponse from a JSON string
am_i_cited_eshop_status_map_response_instance = AmICitedEshopStatusMapResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopStatusMapResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_status_map_response_dict = am_i_cited_eshop_status_map_response_instance.to_dict()
# create an instance of AmICitedEshopStatusMapResponse from a dict
am_i_cited_eshop_status_map_response_from_dict = AmICitedEshopStatusMapResponse.from_dict(am_i_cited_eshop_status_map_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


