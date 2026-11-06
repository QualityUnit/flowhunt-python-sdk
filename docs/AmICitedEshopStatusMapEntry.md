# AmICitedEshopStatusMapEntry

What one of a shop's own order status names means.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**order_status_raw** | **str** |  | 
**order_state** | [**OrderState**](OrderState.md) |  | 
**is_cancelled** | **bool** |  | [optional] [default to False]
**counts_as_realized_revenue** | **bool** | Normally null. Whether an order earned money follows from the matrix over (state, payment kind); this overrides it for the one status no matrix can classify. | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_eshop_status_map_entry import AmICitedEshopStatusMapEntry

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopStatusMapEntry from a JSON string
am_i_cited_eshop_status_map_entry_instance = AmICitedEshopStatusMapEntry.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopStatusMapEntry.to_json())

# convert the object into a dict
am_i_cited_eshop_status_map_entry_dict = am_i_cited_eshop_status_map_entry_instance.to_dict()
# create an instance of AmICitedEshopStatusMapEntry from a dict
am_i_cited_eshop_status_map_entry_from_dict = AmICitedEshopStatusMapEntry.from_dict(am_i_cited_eshop_status_map_entry_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


