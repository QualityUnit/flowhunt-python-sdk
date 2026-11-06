# AmICitedEshopRetentionResponse

The retention group for one domain and cohort window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cohorts** | [**List[AmICitedEshopCohortCell]**](AmICitedEshopCohortCell.md) |  | 
**mature_retention** | **Dict[str, float]** | Size-weighted retention per month-since, mature cohorts only. | 
**mature_cohorts** | [**List[AmICitedEshopCohortCell]**](AmICitedEshopCohortCell.md) | Completed cohort periods. Younger periods are absent. | 
**mature_observations** | **Dict[str, int]** |  | 
**mature_has_enough_data** | **Dict[str, bool]** |  | 
**segments** | [**List[AmICitedEshopSegmentTotals]**](AmICitedEshopSegmentTotals.md) |  | 
**top_customers** | [**List[AmICitedEshopTopCustomer]**](AmICitedEshopTopCustomer.md) |  | 
**currency_code** | **str** |  | 
**observation_start** | **date** |  | 
**observation_end** | **date** |  | 
**maturity_rule** | **str** |  | 
**mature_cohort_age_days** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_retention_response import AmICitedEshopRetentionResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopRetentionResponse from a JSON string
am_i_cited_eshop_retention_response_instance = AmICitedEshopRetentionResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopRetentionResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_retention_response_dict = am_i_cited_eshop_retention_response_instance.to_dict()
# create an instance of AmICitedEshopRetentionResponse from a dict
am_i_cited_eshop_retention_response_from_dict = AmICitedEshopRetentionResponse.from_dict(am_i_cited_eshop_retention_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


