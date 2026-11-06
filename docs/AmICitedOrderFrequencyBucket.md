# AmICitedOrderFrequencyBucket

How many customers have placed exactly this many lifetime orders.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**label** | **str** |  | 
**customer_count** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_order_frequency_bucket import AmICitedOrderFrequencyBucket

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedOrderFrequencyBucket from a JSON string
am_i_cited_order_frequency_bucket_instance = AmICitedOrderFrequencyBucket.from_json(json)
# print the JSON string representation of the object
print(AmICitedOrderFrequencyBucket.to_json())

# convert the object into a dict
am_i_cited_order_frequency_bucket_dict = am_i_cited_order_frequency_bucket_instance.to_dict()
# create an instance of AmICitedOrderFrequencyBucket from a dict
am_i_cited_order_frequency_bucket_from_dict = AmICitedOrderFrequencyBucket.from_dict(am_i_cited_order_frequency_bucket_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


