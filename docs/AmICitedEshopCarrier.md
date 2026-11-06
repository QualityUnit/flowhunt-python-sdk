# AmICitedEshopCarrier

One shipping carrier: how much it moved, and how heavy on average.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**shipping_carrier** | **str** |  | 
**orders** | **int** |  | 
**revenue_net_micros** | **int** |  | 
**avg_weight_grams** | **float** | Null when this carrier&#39;s platform never reports a weight, rather than an average dragged toward zero by it. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_carrier import AmICitedEshopCarrier

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopCarrier from a JSON string
am_i_cited_eshop_carrier_instance = AmICitedEshopCarrier.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopCarrier.to_json())

# convert the object into a dict
am_i_cited_eshop_carrier_dict = am_i_cited_eshop_carrier_instance.to_dict()
# create an instance of AmICitedEshopCarrier from a dict
am_i_cited_eshop_carrier_from_dict = AmICitedEshopCarrier.from_dict(am_i_cited_eshop_carrier_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


