# AmICitedEshopProductFactCoverage

How many current listings contain one optional fact family.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**numerator** | **int** |  | 
**denominator** | **int** |  | 
**share** | **float** |  | 
**state** | **str** | Unavailable with no eligible listings; not_imported when listings exist but the connector supplied no values. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_product_fact_coverage import AmICitedEshopProductFactCoverage

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopProductFactCoverage from a JSON string
am_i_cited_eshop_product_fact_coverage_instance = AmICitedEshopProductFactCoverage.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopProductFactCoverage.to_json())

# convert the object into a dict
am_i_cited_eshop_product_fact_coverage_dict = am_i_cited_eshop_product_fact_coverage_instance.to_dict()
# create an instance of AmICitedEshopProductFactCoverage from a dict
am_i_cited_eshop_product_fact_coverage_from_dict = AmICitedEshopProductFactCoverage.from_dict(am_i_cited_eshop_product_fact_coverage_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


