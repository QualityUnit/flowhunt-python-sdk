# AmICitedOrganicLiftDay

One day's spend and weighted branded/non-branded organic measurements.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **date** |  | 
**ad_spend_micros** | **int** |  | 
**channels** | [**List[AmICitedOrganicLiftChannelDay]**](AmICitedOrganicLiftChannelDay.md) | Per-platform split of ad_spend_micros with that day&#39;s paid clicks. | 
**branded_clicks** | **int** |  | 
**branded_impressions** | **int** |  | 
**branded_average_position** | **float** |  | 
**non_branded_clicks** | **int** |  | 
**non_branded_impressions** | **int** |  | 
**non_branded_average_position** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_organic_lift_day import AmICitedOrganicLiftDay

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedOrganicLiftDay from a JSON string
am_i_cited_organic_lift_day_instance = AmICitedOrganicLiftDay.from_json(json)
# print the JSON string representation of the object
print(AmICitedOrganicLiftDay.to_json())

# convert the object into a dict
am_i_cited_organic_lift_day_dict = am_i_cited_organic_lift_day_instance.to_dict()
# create an instance of AmICitedOrganicLiftDay from a dict
am_i_cited_organic_lift_day_from_dict = AmICitedOrganicLiftDay.from_dict(am_i_cited_organic_lift_day_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


