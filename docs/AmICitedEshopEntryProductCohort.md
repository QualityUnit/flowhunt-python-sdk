# AmICitedEshopEntryProductCohort

Customers who all started with the same product, and what they became.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**first_product_key** | **str** |  | 
**product_name** | **str** |  | 
**product_url** | **str** | The shop&#39;s page for the product, empty when the catalogue has none. | [optional] [default to '']
**cohort_size** | **int** |  | 
**low_sample** | **bool** | True when fewer customers were acquired than minimum_sample_size. | 
**reached_second** | **int** |  | 
**reached_third** | **int** |  | 
**lifetime_revenue_micros** | **int** |  | 
**lifetime_cm2_micros** | **int** |  | 
**reached_second_share** | **float** |  | 
**reached_second_share_low** | **float** | Lower Wilson 95% bound on reached_second_share. | 
**reached_second_share_high** | **float** | Upper Wilson 95% bound on reached_second_share. | 
**reached_third_share** | **float** |  | 
**avg_lifetime_revenue_micros** | **float** |  | 
**avg_lifetime_cm2_micros** | **float** |  | 
**avg_orders_per_customer** | **float** |  | 
**median_days_between_orders** | **float** |  | 
**median_days_between_orders_sample_size** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_entry_product_cohort import AmICitedEshopEntryProductCohort

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopEntryProductCohort from a JSON string
am_i_cited_eshop_entry_product_cohort_instance = AmICitedEshopEntryProductCohort.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopEntryProductCohort.to_json())

# convert the object into a dict
am_i_cited_eshop_entry_product_cohort_dict = am_i_cited_eshop_entry_product_cohort_instance.to_dict()
# create an instance of AmICitedEshopEntryProductCohort from a dict
am_i_cited_eshop_entry_product_cohort_from_dict = AmICitedEshopEntryProductCohort.from_dict(am_i_cited_eshop_entry_product_cohort_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


