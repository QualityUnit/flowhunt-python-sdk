# AmICitedEshopEntryProductResponse

The entry-product group for one domain and window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**retention_by_entry_product** | [**List[AmICitedEshopEntryProductCohort]**](AmICitedEshopEntryProductCohort.md) |  | 
**top_entry_products** | [**List[AmICitedEshopEntryProductCohort]**](AmICitedEshopEntryProductCohort.md) | Ranked by repeat rate, capped at 20. | 
**time_to_second_order** | [**List[AmICitedEshopTimeToSecondOrder]**](AmICitedEshopTimeToSecondOrder.md) |  | 
**entry_funnel** | [**AmICitedEshopEntryFunnel**](AmICitedEshopEntryFunnel.md) |  | 
**refill_timing** | [**AmICitedEshopRefillCohortTiming**](AmICitedEshopRefillCohortTiming.md) |  | 
**refill_buckets** | [**List[AmICitedEshopRefillBucket]**](AmICitedEshopRefillBucket.md) |  | 
**paid_eligibility** | [**List[AmICitedEshopPaidEligibility]**](AmICitedEshopPaidEligibility.md) |  | 
**same_item_repeat** | [**List[AmICitedEshopSameItemRepeat]**](AmICitedEshopSameItemRepeat.md) |  | 
**purchase_frequency** | [**List[AmICitedEshopPurchaseFrequencyBucket]**](AmICitedEshopPurchaseFrequencyBucket.md) |  | 
**earliest_covered_date** | **date** | A customer whose real first purchase predates this date looks new on their first imported order, so acquisition figures just after it read high for a reason the data cannot see past. | 
**observation_end** | **date** |  | 
**minimum_cohort_size** | **int** |  | 
**minimum_sample_size** | **int** | Acquired customers an entry product needs before its repeat rate is ranked; smaller cohorts are listed after the ranked ones. | 
**entry_bucket_bounds_micros** | **List[int]** |  | 
**currency_code** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_entry_product_response import AmICitedEshopEntryProductResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopEntryProductResponse from a JSON string
am_i_cited_eshop_entry_product_response_instance = AmICitedEshopEntryProductResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopEntryProductResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_entry_product_response_dict = am_i_cited_eshop_entry_product_response_instance.to_dict()
# create an instance of AmICitedEshopEntryProductResponse from a dict
am_i_cited_eshop_entry_product_response_from_dict = AmICitedEshopEntryProductResponse.from_dict(am_i_cited_eshop_entry_product_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


