# AmICitedEshopCrossSourceResponse

HTTP response containing all four cross-source reports.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel_pnl** | [**List[AmICitedChannelPerformance]**](AmICitedChannelPerformance.md) |  | 
**blended_acquisition** | [**AmICitedBlendedAcquisition**](AmICitedBlendedAcquisition.md) |  | 
**paid_organic_lift** | [**AmICitedPaidOrganicLift**](AmICitedPaidOrganicLift.md) |  | 
**hourly_alignment** | [**List[AmICitedHourlyAlignment]**](AmICitedHourlyAlignment.md) |  | 
**largest_hourly_divergences** | **List[int]** |  | 
**day_of_month_alignment** | [**List[AmICitedPeriodAlignment]**](AmICitedPeriodAlignment.md) |  | 
**monthly_alignment** | [**List[AmICitedPeriodAlignment]**](AmICitedPeriodAlignment.md) |  | 
**currency_code** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_cross_source_response import AmICitedEshopCrossSourceResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopCrossSourceResponse from a JSON string
am_i_cited_eshop_cross_source_response_instance = AmICitedEshopCrossSourceResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopCrossSourceResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_cross_source_response_dict = am_i_cited_eshop_cross_source_response_instance.to_dict()
# create an instance of AmICitedEshopCrossSourceResponse from a dict
am_i_cited_eshop_cross_source_response_from_dict = AmICitedEshopCrossSourceResponse.from_dict(am_i_cited_eshop_cross_source_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


