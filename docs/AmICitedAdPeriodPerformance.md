# AmICitedAdPeriodPerformance

Daily or weekly CPO and ROAS, overall or for one platform.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**period_start** | **date** |  | 
**period_end** | **date** |  | 
**ad_platform** | **str** | Null for all connected platforms. | 
**spend_micros** | **int** |  | 
**orders** | **float** | All shop orders on the row with no platform; on a platform row, the orders last-click attributed to that platform, an estimate. | 
**revenue_micros** | **int** | All shop revenue on the row with no platform; on a platform row, the revenue last-click attributed to that platform, an estimate. | 
**cpo_micros** | **float** |  | 
**roas** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_ad_period_performance import AmICitedAdPeriodPerformance

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAdPeriodPerformance from a JSON string
am_i_cited_ad_period_performance_instance = AmICitedAdPeriodPerformance.from_json(json)
# print the JSON string representation of the object
print(AmICitedAdPeriodPerformance.to_json())

# convert the object into a dict
am_i_cited_ad_period_performance_dict = am_i_cited_ad_period_performance_instance.to_dict()
# create an instance of AmICitedAdPeriodPerformance from a dict
am_i_cited_ad_period_performance_from_dict = AmICitedAdPeriodPerformance.from_dict(am_i_cited_ad_period_performance_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


