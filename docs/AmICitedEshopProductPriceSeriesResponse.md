# AmICitedEshopProductPriceSeriesResponse

Every product's achieved price, day by day, over a window.  Flat rather than grouped by product: the client slices it once for the whole table, and a nested shape would repeat every product key as an object header for a handful of points.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**points** | [**List[AmICitedEshopProductPricePointResponse]**](AmICitedEshopProductPricePointResponse.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_product_price_series_response import AmICitedEshopProductPriceSeriesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopProductPriceSeriesResponse from a JSON string
am_i_cited_eshop_product_price_series_response_instance = AmICitedEshopProductPriceSeriesResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopProductPriceSeriesResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_product_price_series_response_dict = am_i_cited_eshop_product_price_series_response_instance.to_dict()
# create an instance of AmICitedEshopProductPriceSeriesResponse from a dict
am_i_cited_eshop_product_price_series_response_from_dict = AmICitedEshopProductPriceSeriesResponse.from_dict(am_i_cited_eshop_product_price_series_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


