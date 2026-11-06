# AdDeliveryMetricsResponse

Summed delivery metrics and their ratios, the same for every ad platform.  Meta and LinkedIn performance and campaign reports carry these nine fields; only the filter-options shape and the row label differ between them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**spend_micros** | **int** |  | 
**impressions** | **int** |  | 
**clicks** | **int** |  | 
**link_clicks** | **int** |  | 
**conversions** | **float** |  | 
**conversion_value_micros** | **int** |  | 
**ctr** | **float** |  | 
**cpc_micros** | **float** |  | 
**cpa_micros** | **float** |  | 

## Example

```python
from flowhunt.models.ad_delivery_metrics_response import AdDeliveryMetricsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AdDeliveryMetricsResponse from a JSON string
ad_delivery_metrics_response_instance = AdDeliveryMetricsResponse.from_json(json)
# print the JSON string representation of the object
print(AdDeliveryMetricsResponse.to_json())

# convert the object into a dict
ad_delivery_metrics_response_dict = ad_delivery_metrics_response_instance.to_dict()
# create an instance of AdDeliveryMetricsResponse from a dict
ad_delivery_metrics_response_from_dict = AdDeliveryMetricsResponse.from_dict(ad_delivery_metrics_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


