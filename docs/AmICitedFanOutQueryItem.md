# AmICitedFanOutQueryItem

One categorized fan-out sub-query derived from a prompt.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query_text** | **str** |  | 
**category** | **str** |  | 
**category_confidence** | **float** |  | [optional] 
**intent** | **str** |  | [optional] 
**query_relevancy** | **float** |  | [optional] 
**search_volume** | **int** |  | [optional] 
**cpc** | **float** |  | [optional] 
**competition** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_fan_out_query_item import AmICitedFanOutQueryItem

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedFanOutQueryItem from a JSON string
am_i_cited_fan_out_query_item_instance = AmICitedFanOutQueryItem.from_json(json)
# print the JSON string representation of the object
print(AmICitedFanOutQueryItem.to_json())

# convert the object into a dict
am_i_cited_fan_out_query_item_dict = am_i_cited_fan_out_query_item_instance.to_dict()
# create an instance of AmICitedFanOutQueryItem from a dict
am_i_cited_fan_out_query_item_from_dict = AmICitedFanOutQueryItem.from_dict(am_i_cited_fan_out_query_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


