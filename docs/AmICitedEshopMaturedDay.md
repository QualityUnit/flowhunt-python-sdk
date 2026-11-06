# AmICitedEshopMaturedDay

One day, as the ledger booked it and as its cohort has matured it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **str** |  | 
**booked_profit_micros** | **int** | The ledger&#39;s own Profit column for this day, unchanged. | 
**matured_profit_micros** | **int** | The same day plus the contribution of later orders by the customers it acquired. | 
**recurring_uplift_micros** | **int** |  | 
**days_to_green** | **int** | Age at which the running total first reached zero; 0 when green as booked, null when it has not. | 
**observed_days** | **int** | How long this day has been watched, which bounds how far it could have matured. | 
**repeat_orders** | **int** |  | 
**repeat_customers** | **int** |  | 
**acquired_customers** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_matured_day import AmICitedEshopMaturedDay

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopMaturedDay from a JSON string
am_i_cited_eshop_matured_day_instance = AmICitedEshopMaturedDay.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopMaturedDay.to_json())

# convert the object into a dict
am_i_cited_eshop_matured_day_dict = am_i_cited_eshop_matured_day_instance.to_dict()
# create an instance of AmICitedEshopMaturedDay from a dict
am_i_cited_eshop_matured_day_from_dict = AmICitedEshopMaturedDay.from_dict(am_i_cited_eshop_matured_day_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


