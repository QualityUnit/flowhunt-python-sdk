# AmICitedRevenueBucket

How many orders fell in one revenue band.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**floor_micros** | **int** |  | 
**ceiling_micros** | **int** | Null for the open-ended top band. | 
**order_count** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_revenue_bucket import AmICitedRevenueBucket

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedRevenueBucket from a JSON string
am_i_cited_revenue_bucket_instance = AmICitedRevenueBucket.from_json(json)
# print the JSON string representation of the object
print(AmICitedRevenueBucket.to_json())

# convert the object into a dict
am_i_cited_revenue_bucket_dict = am_i_cited_revenue_bucket_instance.to_dict()
# create an instance of AmICitedRevenueBucket from a dict
am_i_cited_revenue_bucket_from_dict = AmICitedRevenueBucket.from_dict(am_i_cited_revenue_bucket_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


