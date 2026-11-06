# AmICitedEshopCohortCell

One cohort, one month after acquisition.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cohort_month** | **date** |  | 
**months_since** | **int** |  | 
**cohort_customers** | **int** |  | 
**active_customers** | **int** |  | 
**orders** | **int** |  | 
**revenue_net_micros** | **int** |  | 
**cumulative_revenue_micros** | **int** |  | 
**cumulative_cm2_micros** | **int** |  | 
**cohort_age_days** | **int** |  | 
**retention** | **float** | Null for an empty cohort: nobody left, because nobody joined. | 
**revenue_per_customer_micros** | **float** | Cumulative revenue per acquired customer. Null for an empty cohort. | 
**is_mature** | **bool** | Whether the cohort is old enough for its curve to have settled. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_cohort_cell import AmICitedEshopCohortCell

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopCohortCell from a JSON string
am_i_cited_eshop_cohort_cell_instance = AmICitedEshopCohortCell.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopCohortCell.to_json())

# convert the object into a dict
am_i_cited_eshop_cohort_cell_dict = am_i_cited_eshop_cohort_cell_instance.to_dict()
# create an instance of AmICitedEshopCohortCell from a dict
am_i_cited_eshop_cohort_cell_from_dict = AmICitedEshopCohortCell.from_dict(am_i_cited_eshop_cohort_cell_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


