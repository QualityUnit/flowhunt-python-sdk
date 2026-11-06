# AmICitedDowntime

Site downtime in the report window and the ad spend estimated during it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**windows** | [**List[AmICitedDowntimeWindow]**](AmICitedDowntimeWindow.md) |  | [optional] [default to []]
**down_minutes** | **int** |  | [optional] [default to 0]
**days** | [**List[AmICitedDowntimeDay]**](AmICitedDowntimeDay.md) |  | [optional] [default to []]
**estimated_spend** | [**List[AmICitedDowntimePlatformSpend]**](AmICitedDowntimePlatformSpend.md) |  | [optional] [default to []]
**estimated_spend_total_micros** | **int** | Estimate of spend that ran while the site was down, in the report currency, summed over platforms. | [optional] [default to 0]
**timezone** | **str** | Shop timezone the days and hours are read in. | [optional] [default to 'UTC']

## Example

```python
from flowhunt.models.am_i_cited_downtime import AmICitedDowntime

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedDowntime from a JSON string
am_i_cited_downtime_instance = AmICitedDowntime.from_json(json)
# print the JSON string representation of the object
print(AmICitedDowntime.to_json())

# convert the object into a dict
am_i_cited_downtime_dict = am_i_cited_downtime_instance.to_dict()
# create an instance of AmICitedDowntime from a dict
am_i_cited_downtime_from_dict = AmICitedDowntime.from_dict(am_i_cited_downtime_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


