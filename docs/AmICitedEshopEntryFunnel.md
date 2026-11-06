# AmICitedEshopEntryFunnel

How far the acquired cohort got, one step at a time.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**acquired** | **int** |  | 
**reached_second** | **int** |  | 
**reached_third** | **int** |  | 
**reached_fourth** | **int** |  | 
**share_reached_second** | **float** |  | 
**share_reached_third** | **float** |  | 
**share_reached_fourth** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_entry_funnel import AmICitedEshopEntryFunnel

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopEntryFunnel from a JSON string
am_i_cited_eshop_entry_funnel_instance = AmICitedEshopEntryFunnel.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopEntryFunnel.to_json())

# convert the object into a dict
am_i_cited_eshop_entry_funnel_dict = am_i_cited_eshop_entry_funnel_instance.to_dict()
# create an instance of AmICitedEshopEntryFunnel from a dict
am_i_cited_eshop_entry_funnel_from_dict = AmICitedEshopEntryFunnel.from_dict(am_i_cited_eshop_entry_funnel_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


