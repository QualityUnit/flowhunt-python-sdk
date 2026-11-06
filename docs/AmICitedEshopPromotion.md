# AmICitedEshopPromotion

One explicit promotion's allocated discount and associated revenue.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**promotion_code** | **str** |  | 
**promotion_id** | **str** |  | 
**promotion_name** | **str** |  | 
**promotion_type_raw** | **str** |  | 
**allocated_discount_micros** | **int** |  | 
**affected_orders** | **int** |  | 
**associated_revenue_micros** | **int** | Revenue of realized orders carrying the promotion; not attribution. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_promotion import AmICitedEshopPromotion

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopPromotion from a JSON string
am_i_cited_eshop_promotion_instance = AmICitedEshopPromotion.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopPromotion.to_json())

# convert the object into a dict
am_i_cited_eshop_promotion_dict = am_i_cited_eshop_promotion_instance.to_dict()
# create an instance of AmICitedEshopPromotion from a dict
am_i_cited_eshop_promotion_from_dict = AmICitedEshopPromotion.from_dict(am_i_cited_eshop_promotion_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


