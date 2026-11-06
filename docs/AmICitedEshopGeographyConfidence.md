# AmICitedEshopGeographyConfidence

Location coverage and the smallest samples shown in rankings.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total_orders** | **int** |  | 
**unlocated_revenue_micros** | **int** |  | 
**unlocated_revenue_share** | **float** |  | 
**smallest_ranked_country_orders** | **int** |  | 
**smallest_ranked_city_orders** | **int** |  | 
**countries_below_rank_floor** | **int** |  | 
**cities_below_rank_floor** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_geography_confidence import AmICitedEshopGeographyConfidence

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopGeographyConfidence from a JSON string
am_i_cited_eshop_geography_confidence_instance = AmICitedEshopGeographyConfidence.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopGeographyConfidence.to_json())

# convert the object into a dict
am_i_cited_eshop_geography_confidence_dict = am_i_cited_eshop_geography_confidence_instance.to_dict()
# create an instance of AmICitedEshopGeographyConfidence from a dict
am_i_cited_eshop_geography_confidence_from_dict = AmICitedEshopGeographyConfidence.from_dict(am_i_cited_eshop_geography_confidence_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


