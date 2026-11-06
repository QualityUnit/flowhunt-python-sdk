# AmICitedEshopTimeToSecondOrder

How long an entry product's customers took to come back, if they did.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**first_product_key** | **str** |  | 
**product_name** | **str** |  | 
**sample_size** | **int** |  | 
**median_days** | **float** | Null with no repeat buyers yet: there is no distribution to describe. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_time_to_second_order import AmICitedEshopTimeToSecondOrder

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopTimeToSecondOrder from a JSON string
am_i_cited_eshop_time_to_second_order_instance = AmICitedEshopTimeToSecondOrder.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopTimeToSecondOrder.to_json())

# convert the object into a dict
am_i_cited_eshop_time_to_second_order_dict = am_i_cited_eshop_time_to_second_order_instance.to_dict()
# create an instance of AmICitedEshopTimeToSecondOrder from a dict
am_i_cited_eshop_time_to_second_order_from_dict = AmICitedEshopTimeToSecondOrder.from_dict(am_i_cited_eshop_time_to_second_order_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


