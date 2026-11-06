# AmICitedEshopOperationsResponse

How much of the suite's margin is measured, and what would improve it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**coverage_by_day** | [**List[AmICitedEshopCoverageDay]**](AmICitedEshopCoverageDay.md) |  | 
**covered_micros** | **int** |  | 
**assumed_micros** | **int** |  | 
**covered_share** | **float** | Null when nothing sold: no revenue is not zero coverage. | 
**missing_cost_products** | [**List[AmICitedEshopMissingCostProduct]**](AmICitedEshopMissingCostProduct.md) | Complete, not top-N — a truncated work list reads as finished. | 
**currency_code** | **str** |  | 
**carrier_returns** | [**List[AmICitedEshopCarrierReturn]**](AmICitedEshopCarrierReturn.md) |  | [optional] 
**status_refund_proxy** | [**List[AmICitedEshopStatusRefundProxy]**](AmICitedEshopStatusRefundProxy.md) |  | [optional] 
**expense_source_mix** | [**List[AmICitedEshopExpenseSource]**](AmICitedEshopExpenseSource.md) |  | [optional] 
**lifecycle** | [**AmICitedEshopLifecycleSummary**](AmICitedEshopLifecycleSummary.md) |  | 
**promotions** | [**AmICitedEshopPromotionsReport**](AmICitedEshopPromotionsReport.md) |  | 
**assertions** | [**List[AmICitedEshopDataAssertion]**](AmICitedEshopDataAssertion.md) |  | 
**health** | [**AmICitedReportHealthResponse**](AmICitedReportHealthResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_eshop_operations_response import AmICitedEshopOperationsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopOperationsResponse from a JSON string
am_i_cited_eshop_operations_response_instance = AmICitedEshopOperationsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopOperationsResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_operations_response_dict = am_i_cited_eshop_operations_response_instance.to_dict()
# create an instance of AmICitedEshopOperationsResponse from a dict
am_i_cited_eshop_operations_response_from_dict = AmICitedEshopOperationsResponse.from_dict(am_i_cited_eshop_operations_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


