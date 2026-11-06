# AmICitedEshopPurchaseFrequencyBucket

How many (customer, product) pairs repurchased exactly this many times.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**times_purchased** | **int** |  | 
**pair_count** | **int** |  | 
**label** | **str** | The bucket&#39;s display label, e.g. \&quot;2x\&quot; or \&quot;5+\&quot;. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_purchase_frequency_bucket import AmICitedEshopPurchaseFrequencyBucket

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopPurchaseFrequencyBucket from a JSON string
am_i_cited_eshop_purchase_frequency_bucket_instance = AmICitedEshopPurchaseFrequencyBucket.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopPurchaseFrequencyBucket.to_json())

# convert the object into a dict
am_i_cited_eshop_purchase_frequency_bucket_dict = am_i_cited_eshop_purchase_frequency_bucket_instance.to_dict()
# create an instance of AmICitedEshopPurchaseFrequencyBucket from a dict
am_i_cited_eshop_purchase_frequency_bucket_from_dict = AmICitedEshopPurchaseFrequencyBucket.from_dict(am_i_cited_eshop_purchase_frequency_bucket_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


