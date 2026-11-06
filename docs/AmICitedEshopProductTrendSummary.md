# AmICitedEshopProductTrendSummary

Movement totals across the complete filtered product set.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** |  | 
**rising** | **int** |  | 
**falling** | **int** |  | 
**net_micros** | **float** |  | 
**cost_unavailable** | **int** |  | 
**total** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_product_trend_summary import AmICitedEshopProductTrendSummary

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopProductTrendSummary from a JSON string
am_i_cited_eshop_product_trend_summary_instance = AmICitedEshopProductTrendSummary.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopProductTrendSummary.to_json())

# convert the object into a dict
am_i_cited_eshop_product_trend_summary_dict = am_i_cited_eshop_product_trend_summary_instance.to_dict()
# create an instance of AmICitedEshopProductTrendSummary from a dict
am_i_cited_eshop_product_trend_summary_from_dict = AmICitedEshopProductTrendSummary.from_dict(am_i_cited_eshop_product_trend_summary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


