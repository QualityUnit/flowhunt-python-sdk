# AmICitedEshopLtvResponse

What a customer is worth: the curve, the cohorts, and the spread.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**curve** | [**List[AmICitedEshopLtvCurvePoint]**](AmICitedEshopLtvCurvePoint.md) |  | 
**cohorts** | [**List[AmICitedEshopLtvCohort]**](AmICitedEshopLtvCohort.md) |  | 
**bands** | [**List[AmICitedEshopLtvBand]**](AmICitedEshopLtvBand.md) |  | 
**cuts** | [**List[AmICitedEshopLtvCut]**](AmICitedEshopLtvCut.md) | Lifetime value by how the customer arrived. Value always comes from the same place, so the cuts cannot total to different lifetime values. | 
**lifespans** | [**List[AmICitedEshopLtvLifespan]**](AmICitedEshopLtvLifespan.md) |  | 
**by_orders** | [**List[AmICitedEshopLtvByOrders]**](AmICitedEshopLtvByOrders.md) |  | 
**cohort_payback** | [**List[AmICitedEshopCohortPayback]**](AmICitedEshopCohortPayback.md) |  | 
**value_by_order_sequence** | [**List[AmICitedEshopValueByOrderSequence]**](AmICitedEshopValueByOrderSequence.md) | Only reached positions. Multi-order days use the day&#39;s per-order average. | 
**projection** | [**AmICitedEshopLtvProjection**](AmICitedEshopLtvProjection.md) | Labelled an estimate wherever it is shown. Read from every cohort in the lookback, never only the selected window. | 
**customers** | **int** |  | 
**average_ltv_micros** | **float** | Revenue per customer to date, over every customer the shop has: what they have spent so far, not a lifetime. The bands beside it are what stops this being read as a typical customer -- a few carry a third of the total, and the mean sits above most of the shop. | 
**currency_code** | **str** |  | 
**mature_cohort_age_days** | **int** |  | 
**observation_start** | **date** |  | 
**observation_end** | **date** |  | 
**acquisition_cohort_start** | **date** |  | 
**acquisition_cohort_end** | **date** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_ltv_response import AmICitedEshopLtvResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopLtvResponse from a JSON string
am_i_cited_eshop_ltv_response_instance = AmICitedEshopLtvResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopLtvResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_ltv_response_dict = am_i_cited_eshop_ltv_response_instance.to_dict()
# create an instance of AmICitedEshopLtvResponse from a dict
am_i_cited_eshop_ltv_response_from_dict = AmICitedEshopLtvResponse.from_dict(am_i_cited_eshop_ltv_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


