# AmICitedOrderSizeBucket

How many individual orders fell into this revenue bucket.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**label** | **str** |  | 
**order_count** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_order_size_bucket import AmICitedOrderSizeBucket

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedOrderSizeBucket from a JSON string
am_i_cited_order_size_bucket_instance = AmICitedOrderSizeBucket.from_json(json)
# print the JSON string representation of the object
print(AmICitedOrderSizeBucket.to_json())

# convert the object into a dict
am_i_cited_order_size_bucket_dict = am_i_cited_order_size_bucket_instance.to_dict()
# create an instance of AmICitedOrderSizeBucket from a dict
am_i_cited_order_size_bucket_from_dict = AmICitedOrderSizeBucket.from_dict(am_i_cited_order_size_bucket_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


