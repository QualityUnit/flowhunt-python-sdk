# AmICitedAdEfficiencyPoint

Daily CTR, CPC and CPM formed from one platform's summed components.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **date** |  | 
**ad_platform** | **str** |  | 
**spend_micros** | **int** |  | 
**impressions** | **int** |  | 
**clicks** | **int** |  | 
**ctr** | **float** |  | 
**cpc_micros** | **float** |  | 
**cpm_micros** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_ad_efficiency_point import AmICitedAdEfficiencyPoint

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAdEfficiencyPoint from a JSON string
am_i_cited_ad_efficiency_point_instance = AmICitedAdEfficiencyPoint.from_json(json)
# print the JSON string representation of the object
print(AmICitedAdEfficiencyPoint.to_json())

# convert the object into a dict
am_i_cited_ad_efficiency_point_dict = am_i_cited_ad_efficiency_point_instance.to_dict()
# create an instance of AmICitedAdEfficiencyPoint from a dict
am_i_cited_ad_efficiency_point_from_dict = AmICitedAdEfficiencyPoint.from_dict(am_i_cited_ad_efficiency_point_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


