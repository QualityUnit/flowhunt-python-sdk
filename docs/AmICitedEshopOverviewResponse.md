# AmICitedEshopOverviewResponse

What a domain's eshop reports can currently show, and what is missing.  Every report page reads this before drawing. ``gaps`` is the payload that makes the honest-empty-state rule possible: the reports have several ways to be correct and empty, and this says which one applies instead of leaving a screen full of zeros to be read as a shop with no sales.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**is_connected** | **bool** |  | 
**platform** | **str** |  | 
**sync_state** | **str** |  | 
**last_success_at** | **datetime** |  | 
**last_error** | **str** |  | 
**covered_from** | **date** |  | 
**covered_to** | **date** |  | 
**reporting_currency_code** | **str** |  | 
**has_cost_inputs** | **bool** |  | 
**cost_input_period_count** | **int** |  | 
**product_cost_count** | **int** |  | 
**order_status_count** | **int** |  | 
**unmapped_order_statuses** | **int** |  | 
**payment_method_count** | **int** |  | 
**unmapped_payment_methods** | **int** |  | 
**connected_ad_platforms** | **List[str]** |  | 
**stores_customer_identity** | **bool** |  | 
**refunds_available** | **bool** |  | 
**refunds_unavailable_reason** | **str** |  | 
**gaps** | **List[str]** |  | 
**blocking_gaps** | **List[str]** | The subset of gaps that leave every report with nothing real to show. The shell renders these instead of the reports; the rest ride along as warnings on the figures they affect. | 
**is_reportable** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_overview_response import AmICitedEshopOverviewResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopOverviewResponse from a JSON string
am_i_cited_eshop_overview_response_instance = AmICitedEshopOverviewResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopOverviewResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_overview_response_dict = am_i_cited_eshop_overview_response_instance.to_dict()
# create an instance of AmICitedEshopOverviewResponse from a dict
am_i_cited_eshop_overview_response_from_dict = AmICitedEshopOverviewResponse.from_dict(am_i_cited_eshop_overview_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


