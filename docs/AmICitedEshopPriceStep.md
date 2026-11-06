# AmICitedEshopPriceStep

One detected price change, with units/day either side of it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**day** | **date** |  | 
**before_price_micros** | **float** |  | 
**after_price_micros** | **float** |  | 
**before_units_per_day** | **float** |  | 
**after_units_per_day** | **float** |  | 
**price_change_share** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_price_step import AmICitedEshopPriceStep

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopPriceStep from a JSON string
am_i_cited_eshop_price_step_instance = AmICitedEshopPriceStep.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopPriceStep.to_json())

# convert the object into a dict
am_i_cited_eshop_price_step_dict = am_i_cited_eshop_price_step_instance.to_dict()
# create an instance of AmICitedEshopPriceStep from a dict
am_i_cited_eshop_price_step_from_dict = AmICitedEshopPriceStep.from_dict(am_i_cited_eshop_price_step_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


