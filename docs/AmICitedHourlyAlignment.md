# AmICitedHourlyAlignment

One hour's spend and demand shares with nullable ad observation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hour_of_day** | **int** |  | 
**spend_micros** | **int** | Null means no imported ad observation; it does not mean zero spend. | 
**orders** | **int** |  | 
**revenue_micros** | **int** |  | 
**spend_share** | **float** |  | 
**order_share** | **float** |  | 
**share_gap** | **float** |  | 
**absolute_share_gap** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_hourly_alignment import AmICitedHourlyAlignment

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedHourlyAlignment from a JSON string
am_i_cited_hourly_alignment_instance = AmICitedHourlyAlignment.from_json(json)
# print the JSON string representation of the object
print(AmICitedHourlyAlignment.to_json())

# convert the object into a dict
am_i_cited_hourly_alignment_dict = am_i_cited_hourly_alignment_instance.to_dict()
# create an instance of AmICitedHourlyAlignment from a dict
am_i_cited_hourly_alignment_from_dict = AmICitedHourlyAlignment.from_dict(am_i_cited_hourly_alignment_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


