# AmICitedDowntimePlatformSpend

Estimated spend one ad platform ran while the site was down.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ad_platform** | **str** |  | 
**spend_micros** | **int** | Estimate of spend that ran while the site was down, in the report currency; not a measured loss. | 
**method** | **str** | hourly prices each down hour from hourly spend rows; daily_share prorates the day&#39;s spend by down minutes; mixed uses both. | 

## Example

```python
from flowhunt.models.am_i_cited_downtime_platform_spend import AmICitedDowntimePlatformSpend

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedDowntimePlatformSpend from a JSON string
am_i_cited_downtime_platform_spend_instance = AmICitedDowntimePlatformSpend.from_json(json)
# print the JSON string representation of the object
print(AmICitedDowntimePlatformSpend.to_json())

# convert the object into a dict
am_i_cited_downtime_platform_spend_dict = am_i_cited_downtime_platform_spend_instance.to_dict()
# create an instance of AmICitedDowntimePlatformSpend from a dict
am_i_cited_downtime_platform_spend_from_dict = AmICitedDowntimePlatformSpend.from_dict(am_i_cited_downtime_platform_spend_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


