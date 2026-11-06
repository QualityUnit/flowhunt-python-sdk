# AmICitedItemCountBucket

How many orders fell in one item-line-count band.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**floor_items** | **int** |  | 
**ceiling_items** | **int** | Null for the open-ended top band. | 
**order_count** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_item_count_bucket import AmICitedItemCountBucket

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedItemCountBucket from a JSON string
am_i_cited_item_count_bucket_instance = AmICitedItemCountBucket.from_json(json)
# print the JSON string representation of the object
print(AmICitedItemCountBucket.to_json())

# convert the object into a dict
am_i_cited_item_count_bucket_dict = am_i_cited_item_count_bucket_instance.to_dict()
# create an instance of AmICitedItemCountBucket from a dict
am_i_cited_item_count_bucket_from_dict = AmICitedItemCountBucket.from_dict(am_i_cited_item_count_bucket_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


