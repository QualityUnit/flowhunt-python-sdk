# AmICitedGapBucket

How many order-to-order pairs fell into this gap-length bucket.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**label** | **str** |  | 
**pair_count** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_gap_bucket import AmICitedGapBucket

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedGapBucket from a JSON string
am_i_cited_gap_bucket_instance = AmICitedGapBucket.from_json(json)
# print the JSON string representation of the object
print(AmICitedGapBucket.to_json())

# convert the object into a dict
am_i_cited_gap_bucket_dict = am_i_cited_gap_bucket_instance.to_dict()
# create an instance of AmICitedGapBucket from a dict
am_i_cited_gap_bucket_from_dict = AmICitedGapBucket.from_dict(am_i_cited_gap_bucket_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


