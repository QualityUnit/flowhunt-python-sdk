# InstagramPeriodResponse

One window's figures; a metric Meta never returned is null, not zero.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**summed** | **Dict[str, int]** | Action counts summed over the window: views, total_interactions, likes, comments, shares, saves, replies, profile_links_taps, follows, unfollows | 
**daily_average** | **Dict[str, float]** | Unique counts averaged per stored day, since unique people cannot be added up across days: reach, accounts_engaged | 
**followers_change** | **int** | Followers at the window&#39;s last read minus its first | [optional] 

## Example

```python
from flowhunt.models.instagram_period_response import InstagramPeriodResponse

# TODO update the JSON string below
json = "{}"
# create an instance of InstagramPeriodResponse from a JSON string
instagram_period_response_instance = InstagramPeriodResponse.from_json(json)
# print the JSON string representation of the object
print(InstagramPeriodResponse.to_json())

# convert the object into a dict
instagram_period_response_dict = instagram_period_response_instance.to_dict()
# create an instance of InstagramPeriodResponse from a dict
instagram_period_response_from_dict = InstagramPeriodResponse.from_dict(instagram_period_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


