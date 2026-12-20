# ResponseGetGscHourlyInsight


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start_date** | **date** |  | 
**end_date** | **date** |  | 
**report** | **str** |  | 
**model** | **str** |  | 
**currency** | **str** |  | [optional] 
**keywords** | [**List[KeywordRevenueItem]**](KeywordRevenueItem.md) |  | 
**keyword_count** | **int** |  | 
**attributed** | [**RevenueShare**](RevenueShare.md) |  | 
**hidden** | [**RevenueShare**](RevenueShare.md) |  | 
**unmatched** | [**RevenueShare**](RevenueShare.md) |  | 
**lag_buckets** | [**List[LagBucketItem]**](LagBucketItem.md) |  | 
**organic_clicks** | **int** |  | 
**revenue_per_click** | **float** |  | [optional] 
**points** | [**List[PaidPoint]**](PaidPoint.md) |  | 
**incidents** | [**List[AnomalyIncident]**](AnomalyIncident.md) |  | 
**has_orders** | **bool** |  | 
**events** | [**List[EventImpact]**](EventImpact.md) |  | 
**window_hours** | **int** |  | 
**timezone** | **str** |  | 
**cells** | [**List[DemandCellItem]**](DemandCellItem.md) |  | 
**countries** | [**List[CountryHourItem]**](CountryHourItem.md) |  | 
**pulses** | [**List[BrandPulse]**](BrandPulse.md) |  | 
**hours** | [**List[PaidHourItem]**](PaidHourItem.md) |  | 
**intents** | [**List[IntentTotal]**](IntentTotal.md) |  | 
**rows** | [**List[NewPageItem]**](NewPageItem.md) |  | 
**history_start** | **str** |  | [optional] 
**restricted** | **bool** |  | 

## Example

```python
from flowhunt.models.response_get_gsc_hourly_insight import ResponseGetGscHourlyInsight

# TODO update the JSON string below
json = "{}"
# create an instance of ResponseGetGscHourlyInsight from a JSON string
response_get_gsc_hourly_insight_instance = ResponseGetGscHourlyInsight.from_json(json)
# print the JSON string representation of the object
print(ResponseGetGscHourlyInsight.to_json())

# convert the object into a dict
response_get_gsc_hourly_insight_dict = response_get_gsc_hourly_insight_instance.to_dict()
# create an instance of ResponseGetGscHourlyInsight from a dict
response_get_gsc_hourly_insight_from_dict = ResponseGetGscHourlyInsight.from_dict(response_get_gsc_hourly_insight_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


