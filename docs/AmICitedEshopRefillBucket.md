# AmICitedEshopRefillBucket

A fixed entry-order value band and the refill quality it produced.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bucket** | **str** |  | 
**floor_micros** | **int** |  | 
**ceiling_micros** | **int** |  | 
**cohort_size** | **int** |  | 
**refill_by_window** | [**Dict[str, AmICitedEshopRefillWindow]**](AmICitedEshopRefillWindow.md) |  | 
**second_order_value_micros** | **float** |  | 
**contribution_per_entry_customer_micros** | **float** |  | 
**has_enough_data** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_refill_bucket import AmICitedEshopRefillBucket

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopRefillBucket from a JSON string
am_i_cited_eshop_refill_bucket_instance = AmICitedEshopRefillBucket.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopRefillBucket.to_json())

# convert the object into a dict
am_i_cited_eshop_refill_bucket_dict = am_i_cited_eshop_refill_bucket_instance.to_dict()
# create an instance of AmICitedEshopRefillBucket from a dict
am_i_cited_eshop_refill_bucket_from_dict = AmICitedEshopRefillBucket.from_dict(am_i_cited_eshop_refill_bucket_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


