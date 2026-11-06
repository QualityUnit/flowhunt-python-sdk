# AmICitedConcentrationPoint

What share of the window's revenue the top slice of customers holds.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**top_share** | **float** |  | 
**customer_count** | **int** |  | 
**revenue_share** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_concentration_point import AmICitedConcentrationPoint

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedConcentrationPoint from a JSON string
am_i_cited_concentration_point_instance = AmICitedConcentrationPoint.from_json(json)
# print the JSON string representation of the object
print(AmICitedConcentrationPoint.to_json())

# convert the object into a dict
am_i_cited_concentration_point_dict = am_i_cited_concentration_point_instance.to_dict()
# create an instance of AmICitedConcentrationPoint from a dict
am_i_cited_concentration_point_from_dict = AmICitedConcentrationPoint.from_dict(am_i_cited_concentration_point_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


