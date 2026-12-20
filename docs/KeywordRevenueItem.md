# KeywordRevenueItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keyword** | **str** |  | 
**conversions** | **float** |  | 
**revenue** | **float** |  | 
**clicks** | **int** |  | 
**revenue_per_click** | **float** |  | [optional] 
**average_lag_hours** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.keyword_revenue_item import KeywordRevenueItem

# TODO update the JSON string below
json = "{}"
# create an instance of KeywordRevenueItem from a JSON string
keyword_revenue_item_instance = KeywordRevenueItem.from_json(json)
# print the JSON string representation of the object
print(KeywordRevenueItem.to_json())

# convert the object into a dict
keyword_revenue_item_dict = keyword_revenue_item_instance.to_dict()
# create an instance of KeywordRevenueItem from a dict
keyword_revenue_item_from_dict = KeywordRevenueItem.from_dict(keyword_revenue_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


