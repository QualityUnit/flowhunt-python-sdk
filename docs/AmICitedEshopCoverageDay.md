# AmICitedEshopCoverageDay

One day's split of measured against assumed revenue.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **date** |  | 
**covered_micros** | **int** |  | 
**assumed_micros** | **int** |  | 
**covered_share** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_coverage_day import AmICitedEshopCoverageDay

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopCoverageDay from a JSON string
am_i_cited_eshop_coverage_day_instance = AmICitedEshopCoverageDay.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopCoverageDay.to_json())

# convert the object into a dict
am_i_cited_eshop_coverage_day_dict = am_i_cited_eshop_coverage_day_instance.to_dict()
# create an instance of AmICitedEshopCoverageDay from a dict
am_i_cited_eshop_coverage_day_from_dict = AmICitedEshopCoverageDay.from_dict(am_i_cited_eshop_coverage_day_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


