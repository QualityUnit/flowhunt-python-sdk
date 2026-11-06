# GSCCountryInsightsResponse

Market insights, the country × device matrix and the shop's orders.  `shop_connected` is null when the reader may not see shop data, false when no shop is connected to the domain. `country_orders` is null unless a connected shop has imported orders; a country absent from a non-null list sold nothing over the window. Money is in `currency_code`, the domain's reporting currency.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**freshness** | [**OrganicReportFreshnessResponse**](OrganicReportFreshnessResponse.md) |  | [optional] 
**ctr_curve** | **str** |  | [optional] 
**provisional** | **bool** |  | [optional] [default to False]
**insights** | [**List[GSCCountryInsightResponse]**](GSCCountryInsightResponse.md) |  | 
**country_devices** | [**List[GSCCountryDeviceRowResponse]**](GSCCountryDeviceRowResponse.md) |  | 
**shop_connected** | **bool** |  | [optional] 
**currency_code** | **str** |  | [optional] 
**country_orders** | [**List[GSCCountryOrdersResponse]**](GSCCountryOrdersResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.gsc_country_insights_response import GSCCountryInsightsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GSCCountryInsightsResponse from a JSON string
gsc_country_insights_response_instance = GSCCountryInsightsResponse.from_json(json)
# print the JSON string representation of the object
print(GSCCountryInsightsResponse.to_json())

# convert the object into a dict
gsc_country_insights_response_dict = gsc_country_insights_response_instance.to_dict()
# create an instance of GSCCountryInsightsResponse from a dict
gsc_country_insights_response_from_dict = GSCCountryInsightsResponse.from_dict(gsc_country_insights_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


