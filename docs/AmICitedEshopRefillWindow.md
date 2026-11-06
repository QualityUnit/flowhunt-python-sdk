# AmICitedEshopRefillWindow

A fixed refill window with only customers mature enough to judge.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**window_days** | **int** |  | 
**matured_customers** | **int** |  | 
**excluded_customers** | **int** |  | 
**refilled_customers** | **int** |  | 
**refill_share** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_refill_window import AmICitedEshopRefillWindow

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopRefillWindow from a JSON string
am_i_cited_eshop_refill_window_instance = AmICitedEshopRefillWindow.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopRefillWindow.to_json())

# convert the object into a dict
am_i_cited_eshop_refill_window_dict = am_i_cited_eshop_refill_window_instance.to_dict()
# create an instance of AmICitedEshopRefillWindow from a dict
am_i_cited_eshop_refill_window_from_dict = AmICitedEshopRefillWindow.from_dict(am_i_cited_eshop_refill_window_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


