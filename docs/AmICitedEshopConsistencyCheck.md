# AmICitedEshopConsistencyCheck

One comparison between the geo mart and the daily mart it should agree with.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**expected** | **int** |  | 
**actual** | **int** |  | 
**passed** | **bool** | Whether the two marts agree for this window. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_consistency_check import AmICitedEshopConsistencyCheck

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopConsistencyCheck from a JSON string
am_i_cited_eshop_consistency_check_instance = AmICitedEshopConsistencyCheck.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopConsistencyCheck.to_json())

# convert the object into a dict
am_i_cited_eshop_consistency_check_dict = am_i_cited_eshop_consistency_check_instance.to_dict()
# create an instance of AmICitedEshopConsistencyCheck from a dict
am_i_cited_eshop_consistency_check_from_dict = AmICitedEshopConsistencyCheck.from_dict(am_i_cited_eshop_consistency_check_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


