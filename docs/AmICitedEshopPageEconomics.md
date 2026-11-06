# AmICitedEshopPageEconomics

One page or directory: what it cost, and what its products earned.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page** | **str** |  | 
**directory** | **str** |  | 
**cost_micros** | **int** |  | 
**clicks** | **int** |  | 
**impressions** | **int** |  | 
**revenue_net_micros** | **int** |  | 
**contribution_micros** | **int** |  | 
**orders** | **int** |  | 
**roas** | **float** | Null with no spend: an unbounded ratio only says the denominator was zero. | 
**contribution_after_ads_micros** | **int** | Null when no paid platform is connected, rather than presenting advertising as free. | 
**spent_without_earning** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_page_economics import AmICitedEshopPageEconomics

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopPageEconomics from a JSON string
am_i_cited_eshop_page_economics_instance = AmICitedEshopPageEconomics.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopPageEconomics.to_json())

# convert the object into a dict
am_i_cited_eshop_page_economics_dict = am_i_cited_eshop_page_economics_instance.to_dict()
# create an instance of AmICitedEshopPageEconomics from a dict
am_i_cited_eshop_page_economics_from_dict = AmICitedEshopPageEconomics.from_dict(am_i_cited_eshop_page_economics_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


