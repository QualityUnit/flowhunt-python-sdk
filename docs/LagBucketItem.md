# LagBucketItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**conversions** | **float** |  | 
**revenue** | **float** |  | 
**bucket** | **str** |  | 

## Example

```python
from flowhunt.models.lag_bucket_item import LagBucketItem

# TODO update the JSON string below
json = "{}"
# create an instance of LagBucketItem from a JSON string
lag_bucket_item_instance = LagBucketItem.from_json(json)
# print the JSON string representation of the object
print(LagBucketItem.to_json())

# convert the object into a dict
lag_bucket_item_dict = lag_bucket_item_instance.to_dict()
# create an instance of LagBucketItem from a dict
lag_bucket_item_from_dict = LagBucketItem.from_dict(lag_bucket_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


