# AmICitedEshopKpiValuesResponse

One window's nine figures.  Every Optional is a figure that cannot be computed from what the window holds -- no orders, no revenue, no ad account, no customer mart yet. The frontend renders those as unavailable, never as zero: a ROAS of 0 says the advertising failed, and a missing one says nobody connected an account.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**revenue** | **float** |  | 
**post_ad_profit** | **float** |  | 
**ad_spend** | **float** |  | 
**orders** | **int** |  | 
**aov** | **float** |  | 
**cac** | **float** |  | 
**roas** | **float** |  | 
**pre_ad_contribution_margin** | **float** |  | 
**post_ad_margin** | **float** |  | 
**company_margin** | **float** |  | 
**cost_coverage** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_kpi_values_response import AmICitedEshopKpiValuesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopKpiValuesResponse from a JSON string
am_i_cited_eshop_kpi_values_response_instance = AmICitedEshopKpiValuesResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopKpiValuesResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_kpi_values_response_dict = am_i_cited_eshop_kpi_values_response_instance.to_dict()
# create an instance of AmICitedEshopKpiValuesResponse from a dict
am_i_cited_eshop_kpi_values_response_from_dict = AmICitedEshopKpiValuesResponse.from_dict(am_i_cited_eshop_kpi_values_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


