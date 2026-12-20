# NewPageItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page** | **str** |  | 
**first_impression_at** | **str** |  | 
**first_click_at** | **str** |  | [optional] 
**published_at** | **str** |  | [optional] 
**hours_to_first_impression** | **float** |  | [optional] 
**hours_to_first_click** | **float** |  | [optional] 
**clicks** | **int** |  | 
**impressions** | **int** |  | 

## Example

```python
from flowhunt.models.new_page_item import NewPageItem

# TODO update the JSON string below
json = "{}"
# create an instance of NewPageItem from a JSON string
new_page_item_instance = NewPageItem.from_json(json)
# print the JSON string representation of the object
print(NewPageItem.to_json())

# convert the object into a dict
new_page_item_dict = new_page_item_instance.to_dict()
# create an instance of NewPageItem from a dict
new_page_item_from_dict = NewPageItem.from_dict(new_page_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


