# AppPresentationSchemasResponsesAmicitedEshopProductTrendsAmICitedEshopProductTrend

A product trend and the observed-day figures behind it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**window_start** | **date** |  | 
**window_end** | **date** |  | 
**observation_count** | **int** |  | 
**orders** | **int** |  | 
**earlier_contribution_per_observed_day_micros** | **float** |  | 
**later_contribution_per_observed_day_micros** | **float** |  | 
**change_per_observed_day_micros** | **float** |  | 
**change_ratio** | **float** |  | 
**ratio_null_reason** | **str** | Why the change ratio is null, when its baseline is unusable. | 
**status** | **str** |  | 
**direction** | **str** |  | 

## Example

```python
from flowhunt.models.app_presentation_schemas_responses_amicited_eshop_product_trends_am_i_cited_eshop_product_trend import AppPresentationSchemasResponsesAmicitedEshopProductTrendsAmICitedEshopProductTrend

# TODO update the JSON string below
json = "{}"
# create an instance of AppPresentationSchemasResponsesAmicitedEshopProductTrendsAmICitedEshopProductTrend from a JSON string
app_presentation_schemas_responses_amicited_eshop_product_trends_am_i_cited_eshop_product_trend_instance = AppPresentationSchemasResponsesAmicitedEshopProductTrendsAmICitedEshopProductTrend.from_json(json)
# print the JSON string representation of the object
print(AppPresentationSchemasResponsesAmicitedEshopProductTrendsAmICitedEshopProductTrend.to_json())

# convert the object into a dict
app_presentation_schemas_responses_amicited_eshop_product_trends_am_i_cited_eshop_product_trend_dict = app_presentation_schemas_responses_amicited_eshop_product_trends_am_i_cited_eshop_product_trend_instance.to_dict()
# create an instance of AppPresentationSchemasResponsesAmicitedEshopProductTrendsAmICitedEshopProductTrend from a dict
app_presentation_schemas_responses_amicited_eshop_product_trends_am_i_cited_eshop_product_trend_from_dict = AppPresentationSchemasResponsesAmicitedEshopProductTrendsAmICitedEshopProductTrend.from_dict(app_presentation_schemas_responses_amicited_eshop_product_trends_am_i_cited_eshop_product_trend_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


