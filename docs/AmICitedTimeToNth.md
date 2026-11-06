# AmICitedTimeToNth

How long customers take to reach their nth order, from their first.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**order_sequence** | **int** |  | 
**customer_count** | **int** |  | 
**median_days** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_time_to_nth import AmICitedTimeToNth

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedTimeToNth from a JSON string
am_i_cited_time_to_nth_instance = AmICitedTimeToNth.from_json(json)
# print the JSON string representation of the object
print(AmICitedTimeToNth.to_json())

# convert the object into a dict
am_i_cited_time_to_nth_dict = am_i_cited_time_to_nth_instance.to_dict()
# create an instance of AmICitedTimeToNth from a dict
am_i_cited_time_to_nth_from_dict = AmICitedTimeToNth.from_dict(am_i_cited_time_to_nth_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


