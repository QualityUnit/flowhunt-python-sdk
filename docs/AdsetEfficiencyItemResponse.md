# AdsetEfficiencyItemResponse

Pair one ad set's Meta delivery with shop-realized order efficiency.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**adset_id** | **str** |  | 
**adset_name** | **str** |  | 
**spend_micros** | **int** |  | 
**impressions** | **int** |  | 
**reach** | **int** |  | 
**clicks** | **int** |  | 
**link_clicks** | **int** |  | 
**ctr** | **float** |  | 
**cpc_micros** | **float** |  | 
**frequency** | **float** |  | 
**meta_conversions** | **float** |  | 
**realized_orders_in_window** | **int** |  | 
**cost_per_realized_order_micros** | **float** |  | 
**cost_per_realized_order_unavailable_reason** | **str** |  | 

## Example

```python
from flowhunt.models.adset_efficiency_item_response import AdsetEfficiencyItemResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AdsetEfficiencyItemResponse from a JSON string
adset_efficiency_item_response_instance = AdsetEfficiencyItemResponse.from_json(json)
# print the JSON string representation of the object
print(AdsetEfficiencyItemResponse.to_json())

# convert the object into a dict
adset_efficiency_item_response_dict = adset_efficiency_item_response_instance.to_dict()
# create an instance of AdsetEfficiencyItemResponse from a dict
adset_efficiency_item_response_from_dict = AdsetEfficiencyItemResponse.from_dict(adset_efficiency_item_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


