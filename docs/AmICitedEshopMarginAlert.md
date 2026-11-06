# AmICitedEshopMarginAlert

A sustained run outside the prior smoothed margin corridor.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start_date** | **date** |  | 
**end_date** | **date** |  | 
**smoothed_margin** | **float** |  | 
**corridor_low** | **float** |  | 
**corridor_high** | **float** |  | 
**run_days** | **int** |  | 
**direction** | **str** |  | 
**action** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_margin_alert import AmICitedEshopMarginAlert

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopMarginAlert from a JSON string
am_i_cited_eshop_margin_alert_instance = AmICitedEshopMarginAlert.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopMarginAlert.to_json())

# convert the object into a dict
am_i_cited_eshop_margin_alert_dict = am_i_cited_eshop_margin_alert_instance.to_dict()
# create an instance of AmICitedEshopMarginAlert from a dict
am_i_cited_eshop_margin_alert_from_dict = AmICitedEshopMarginAlert.from_dict(am_i_cited_eshop_margin_alert_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


