# AmICitedEshopLtvProjection

The cautious twelve-month estimate, or what it still needs.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**horizon_months** | **int** |  | 
**is_available** | **bool** |  | 
**low_micros** | **float** | Revenue per customer twelve months after the first order, at the low end of the range. Null until the data floor is met. | 
**point_micros** | **float** | The estimate: each cohort&#39;s value to date grown by how older cohorts grew from the same age, the customer-weighted middle cohort. A month no cohort has lived through grows nothing. | 
**high_micros** | **float** |  | 
**eligible_cohorts** | **int** | Cohorts with at least required_months complete months. | 
**eligible_customers** | **int** |  | 
**developed_months** | **int** | The most complete months any cohort has; months past it are assumed to add nothing. | 
**required_cohorts** | **int** |  | 
**required_months** | **int** |  | 
**required_customers** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_ltv_projection import AmICitedEshopLtvProjection

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopLtvProjection from a JSON string
am_i_cited_eshop_ltv_projection_instance = AmICitedEshopLtvProjection.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopLtvProjection.to_json())

# convert the object into a dict
am_i_cited_eshop_ltv_projection_dict = am_i_cited_eshop_ltv_projection_instance.to_dict()
# create an instance of AmICitedEshopLtvProjection from a dict
am_i_cited_eshop_ltv_projection_from_dict = AmICitedEshopLtvProjection.from_dict(am_i_cited_eshop_ltv_projection_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


