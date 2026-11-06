# ImportedCategoryItem

A category an FAQ import created from the CSV's category column.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cat_id** | **str** | ID of the created category | 
**cat_name** | **str** | Name of the created category | 

## Example

```python
from flowhunt.models.imported_category_item import ImportedCategoryItem

# TODO update the JSON string below
json = "{}"
# create an instance of ImportedCategoryItem from a JSON string
imported_category_item_instance = ImportedCategoryItem.from_json(json)
# print the JSON string representation of the object
print(ImportedCategoryItem.to_json())

# convert the object into a dict
imported_category_item_dict = imported_category_item_instance.to_dict()
# create an instance of ImportedCategoryItem from a dict
imported_category_item_from_dict = ImportedCategoryItem.from_dict(imported_category_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


