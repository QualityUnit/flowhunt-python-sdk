# AmICitedEshopPaybackPoint

What the average day is worth once it is this many days old.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**age_days** | **int** |  | 
**average_profit_micros** | **float** |  | 
**green_share** | **float** | Share of the days tracked at this age already in the black, 0 to 1. | 
**days_tracked** | **int** | How many days were old enough to be averaged here. Later ages have fewer. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_payback_point import AmICitedEshopPaybackPoint

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopPaybackPoint from a JSON string
am_i_cited_eshop_payback_point_instance = AmICitedEshopPaybackPoint.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopPaybackPoint.to_json())

# convert the object into a dict
am_i_cited_eshop_payback_point_dict = am_i_cited_eshop_payback_point_instance.to_dict()
# create an instance of AmICitedEshopPaybackPoint from a dict
am_i_cited_eshop_payback_point_from_dict = AmICitedEshopPaybackPoint.from_dict(am_i_cited_eshop_payback_point_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


