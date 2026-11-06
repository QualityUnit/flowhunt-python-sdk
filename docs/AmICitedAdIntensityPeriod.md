# AmICitedAdIntensityPeriod

One window normalized by dates observed in both report inputs.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start** | **date** |  | 
**end** | **date** |  | 
**observed_days** | **int** |  | 
**calendar_days** | **int** |  | 
**spend_micros** | **int** |  | 
**realized_orders** | **int** |  | 
**realized_revenue_micros** | **int** |  | 
**spend_per_observed_day_micros** | **float** |  | 
**orders_per_observed_day** | **float** |  | 
**revenue_per_observed_day_micros** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_ad_intensity_period import AmICitedAdIntensityPeriod

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAdIntensityPeriod from a JSON string
am_i_cited_ad_intensity_period_instance = AmICitedAdIntensityPeriod.from_json(json)
# print the JSON string representation of the object
print(AmICitedAdIntensityPeriod.to_json())

# convert the object into a dict
am_i_cited_ad_intensity_period_dict = am_i_cited_ad_intensity_period_instance.to_dict()
# create an instance of AmICitedAdIntensityPeriod from a dict
am_i_cited_ad_intensity_period_from_dict = AmICitedAdIntensityPeriod.from_dict(am_i_cited_ad_intensity_period_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


