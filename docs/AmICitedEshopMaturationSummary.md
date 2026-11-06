# AmICitedEshopMaturationSummary

The headline figures over every day in the window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**median_days_to_green** | **int** |  | 
**fastest_days_to_green** | **int** |  | 
**slowest_days_to_green** | **int** |  | 
**loss_days** | **int** |  | 
**loss_days_turned_green** | **int** |  | 
**still_red** | **int** |  | 
**still_red_without_acquisition** | **int** | Still red and with nobody acquired, so no repeat custom can ever rescue them. | 
**booked_total_micros** | **int** |  | 
**matured_total_micros** | **int** |  | 
**recurring_uplift_micros** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_maturation_summary import AmICitedEshopMaturationSummary

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopMaturationSummary from a JSON string
am_i_cited_eshop_maturation_summary_instance = AmICitedEshopMaturationSummary.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopMaturationSummary.to_json())

# convert the object into a dict
am_i_cited_eshop_maturation_summary_dict = am_i_cited_eshop_maturation_summary_instance.to_dict()
# create an instance of AmICitedEshopMaturationSummary from a dict
am_i_cited_eshop_maturation_summary_from_dict = AmICitedEshopMaturationSummary.from_dict(am_i_cited_eshop_maturation_summary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


