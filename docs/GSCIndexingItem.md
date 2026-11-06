# GSCIndexingItem

One URL notification accepted by Google's Indexing API.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**type** | **str** |  | [optional] [default to 'URL_UPDATED']

## Example

```python
from flowhunt.models.gsc_indexing_item import GSCIndexingItem

# TODO update the JSON string below
json = "{}"
# create an instance of GSCIndexingItem from a JSON string
gsc_indexing_item_instance = GSCIndexingItem.from_json(json)
# print the JSON string representation of the object
print(GSCIndexingItem.to_json())

# convert the object into a dict
gsc_indexing_item_dict = gsc_indexing_item_instance.to_dict()
# create an instance of GSCIndexingItem from a dict
gsc_indexing_item_from_dict = GSCIndexingItem.from_dict(gsc_indexing_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


