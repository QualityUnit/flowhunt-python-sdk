# AmICitedEshopTradingDaySlot

One week-of-month or payday bucket, with the trading-day count its average was formed over.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**slot** | **int** |  | 
**trading_days** | **int** | How many trading days fell in this bucket — the divisor, shown. | 
**orders** | **int** |  | 
**revenue_net_micros** | **int** |  | 
**cm2_micros** | **int** | None where the block does not ask about margin, not a false zero. | 
**revenue_per_trading_day_micros** | **float** |  | 
**is_representative** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_trading_day_slot import AmICitedEshopTradingDaySlot

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopTradingDaySlot from a JSON string
am_i_cited_eshop_trading_day_slot_instance = AmICitedEshopTradingDaySlot.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopTradingDaySlot.to_json())

# convert the object into a dict
am_i_cited_eshop_trading_day_slot_dict = am_i_cited_eshop_trading_day_slot_instance.to_dict()
# create an instance of AmICitedEshopTradingDaySlot from a dict
am_i_cited_eshop_trading_day_slot_from_dict = AmICitedEshopTradingDaySlot.from_dict(am_i_cited_eshop_trading_day_slot_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


