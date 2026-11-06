# AmICitedFreshnessPoint

One cited URL as one engine placed it — a single dot on the scatter.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider** | **str** |  | 
**url** | **str** |  | 
**host** | **str** |  | 
**band** | **str** |  | 
**age_days** | **int** |  | 
**position** | **float** |  | 
**citations** | **int** |  | 
**is_you** | **bool** |  | 
**modified_at** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_freshness_point import AmICitedFreshnessPoint

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedFreshnessPoint from a JSON string
am_i_cited_freshness_point_instance = AmICitedFreshnessPoint.from_json(json)
# print the JSON string representation of the object
print(AmICitedFreshnessPoint.to_json())

# convert the object into a dict
am_i_cited_freshness_point_dict = am_i_cited_freshness_point_instance.to_dict()
# create an instance of AmICitedFreshnessPoint from a dict
am_i_cited_freshness_point_from_dict = AmICitedFreshnessPoint.from_dict(am_i_cited_freshness_point_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


