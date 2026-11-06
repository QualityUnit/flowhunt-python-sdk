# AmICitedSpendBucketEffectiveness

Outcomes for one stable fixed daily-spend band.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**floor_micros** | **int** |  | 
**ceiling_micros** | **int** | Exclusive upper boundary; null for the open-ended top band. | 
**day_count** | **int** |  | 
**spend_micros** | **int** |  | 
**orders** | **int** |  | 
**revenue_micros** | **int** |  | 
**profit_micros** | **int** |  | 
**roas** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_spend_bucket_effectiveness import AmICitedSpendBucketEffectiveness

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSpendBucketEffectiveness from a JSON string
am_i_cited_spend_bucket_effectiveness_instance = AmICitedSpendBucketEffectiveness.from_json(json)
# print the JSON string representation of the object
print(AmICitedSpendBucketEffectiveness.to_json())

# convert the object into a dict
am_i_cited_spend_bucket_effectiveness_dict = am_i_cited_spend_bucket_effectiveness_instance.to_dict()
# create an instance of AmICitedSpendBucketEffectiveness from a dict
am_i_cited_spend_bucket_effectiveness_from_dict = AmICitedSpendBucketEffectiveness.from_dict(am_i_cited_spend_bucket_effectiveness_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


