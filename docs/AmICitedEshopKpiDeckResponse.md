# AmICitedEshopKpiDeckResponse

The executive deck: a window, its baseline, and the change between.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**current** | [**AmICitedEshopKpiValuesResponse**](AmICitedEshopKpiValuesResponse.md) |  | 
**previous** | [**AmICitedEshopKpiValuesResponse**](AmICitedEshopKpiValuesResponse.md) |  | 
**changes** | **Dict[str, float]** | Percentage change per figure. Null where either side is missing, or where the baseline was zero -- a change from nothing is not a percentage. | 
**sparklines** | **Dict[str, List[float]]** | One value per day the window actually holds. Days with no mart row are absent rather than zero-filled, so a quiet day does not draw as a collapse. | 
**currency_code** | **str** |  | 
**has_ad_data** | **bool** |  | 
**has_comparison** | **bool** |  | 
**margin_is_estimate** | **bool** | Whether profit and the three margins rest on assumed costs: the shop has no cost inputs, or some revenue in the window has no purchase cost and took the assumed margin. The figures are estimates then. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_kpi_deck_response import AmICitedEshopKpiDeckResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopKpiDeckResponse from a JSON string
am_i_cited_eshop_kpi_deck_response_instance = AmICitedEshopKpiDeckResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopKpiDeckResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_kpi_deck_response_dict = am_i_cited_eshop_kpi_deck_response_instance.to_dict()
# create an instance of AmICitedEshopKpiDeckResponse from a dict
am_i_cited_eshop_kpi_deck_response_from_dict = AmICitedEshopKpiDeckResponse.from_dict(am_i_cited_eshop_kpi_deck_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


