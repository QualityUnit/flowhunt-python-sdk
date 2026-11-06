# AmICitedEshopPaidEligibility

Whether measured entry-product contribution safely covers paid CAC.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**first_product_key** | **str** |  | 
**product_name** | **str** |  | 
**product_url** | **str** |  | 
**entry_customers** | **int** |  | 
**matured_customers** | **int** |  | 
**direct_contribution_per_customer_micros** | **float** |  | 
**contribution_ltv_per_customer_micros** | **float** |  | 
**downstream_contribution_per_customer_micros** | **float** |  | 
**safe_acquisition_cost_micros** | **float** |  | 
**acquisition_cost_micros** | **float** |  | 
**verdict** | **str** |  | 
**unavailable_reason** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_paid_eligibility import AmICitedEshopPaidEligibility

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopPaidEligibility from a JSON string
am_i_cited_eshop_paid_eligibility_instance = AmICitedEshopPaidEligibility.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopPaidEligibility.to_json())

# convert the object into a dict
am_i_cited_eshop_paid_eligibility_dict = am_i_cited_eshop_paid_eligibility_instance.to_dict()
# create an instance of AmICitedEshopPaidEligibility from a dict
am_i_cited_eshop_paid_eligibility_from_dict = AmICitedEshopPaidEligibility.from_dict(am_i_cited_eshop_paid_eligibility_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


