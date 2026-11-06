# AmICitedEshopCohortPayback

Observed contribution payback status for one cohort.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cohort_month** | **date** |  | 
**customers** | **int** |  | 
**observed_through_month** | **int** |  | 
**cohort_acquisition_cost_micros** | **int** |  | 
**payback_month** | **int** |  | 
**unavailable_reason** | **str** | Names the missing acquisition-cost input when payback is unavailable. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_cohort_payback import AmICitedEshopCohortPayback

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopCohortPayback from a JSON string
am_i_cited_eshop_cohort_payback_instance = AmICitedEshopCohortPayback.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopCohortPayback.to_json())

# convert the object into a dict
am_i_cited_eshop_cohort_payback_dict = am_i_cited_eshop_cohort_payback_instance.to_dict()
# create an instance of AmICitedEshopCohortPayback from a dict
am_i_cited_eshop_cohort_payback_from_dict = AmICitedEshopCohortPayback.from_dict(am_i_cited_eshop_cohort_payback_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


