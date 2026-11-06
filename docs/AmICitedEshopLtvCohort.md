# AmICitedEshopLtvCohort

One acquisition month, and what it has been worth so far.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cohort_month** | **date** |  | 
**customers** | **int** |  | 
**age_days** | **int** |  | 
**months_observed** | **int** | How far along its own curve this cohort has travelled. A young cohort is not worth less; it has had less time. | 
**revenue_per_customer_micros** | **float** |  | 
**contribution_per_customer_micros** | **float** |  | 
**is_mature** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_ltv_cohort import AmICitedEshopLtvCohort

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopLtvCohort from a JSON string
am_i_cited_eshop_ltv_cohort_instance = AmICitedEshopLtvCohort.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopLtvCohort.to_json())

# convert the object into a dict
am_i_cited_eshop_ltv_cohort_dict = am_i_cited_eshop_ltv_cohort_instance.to_dict()
# create an instance of AmICitedEshopLtvCohort from a dict
am_i_cited_eshop_ltv_cohort_from_dict = AmICitedEshopLtvCohort.from_dict(am_i_cited_eshop_ltv_cohort_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


