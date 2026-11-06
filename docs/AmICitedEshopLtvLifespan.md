# AmICitedEshopLtvLifespan

One cohort: how long its customers stayed, and how many are gone.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cohort_month** | **date** |  | 
**customers** | **int** |  | 
**churned** | **int** | Customers the segment mart calls lost, which each shop&#39;s own median gap between orders defines. A fixed 90 days would call a mattress shop&#39;s healthy customers churned. | 
**lifespan_days** | **float** |  | 
**recency_days** | **float** |  | 
**churn_rate** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_ltv_lifespan import AmICitedEshopLtvLifespan

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopLtvLifespan from a JSON string
am_i_cited_eshop_ltv_lifespan_instance = AmICitedEshopLtvLifespan.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopLtvLifespan.to_json())

# convert the object into a dict
am_i_cited_eshop_ltv_lifespan_dict = am_i_cited_eshop_ltv_lifespan_instance.to_dict()
# create an instance of AmICitedEshopLtvLifespan from a dict
am_i_cited_eshop_ltv_lifespan_from_dict = AmICitedEshopLtvLifespan.from_dict(am_i_cited_eshop_ltv_lifespan_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


