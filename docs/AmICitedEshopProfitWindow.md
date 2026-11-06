# AmICitedEshopProfitWindow

Profit and margin over one cockpit window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**window_days** | **int** |  | 
**observed_days** | **int** |  | 
**company_profit_micros** | **int** |  | 
**revenue_micros** | **int** |  | 
**margin** | **float** |  | 
**unavailable_reason** | **str** |  | 
**margin_is_estimate** | **bool** | Whether this window&#39;s profit and margin rest on assumed costs: the shop has no cost inputs, or some revenue in it has no purchase cost. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_profit_window import AmICitedEshopProfitWindow

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopProfitWindow from a JSON string
am_i_cited_eshop_profit_window_instance = AmICitedEshopProfitWindow.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopProfitWindow.to_json())

# convert the object into a dict
am_i_cited_eshop_profit_window_dict = am_i_cited_eshop_profit_window_instance.to_dict()
# create an instance of AmICitedEshopProfitWindow from a dict
am_i_cited_eshop_profit_window_from_dict = AmICitedEshopProfitWindow.from_dict(am_i_cited_eshop_profit_window_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


