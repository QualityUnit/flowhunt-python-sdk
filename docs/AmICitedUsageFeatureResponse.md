# AmICitedUsageFeatureResponse

Used and limit for one metered feature (limit None is unlimited).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** |  | 
**label** | **str** |  | 
**used** | **int** |  | 
**limit** | **int** |  | 
**resets_at** | **datetime** |  | 
**unit** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_usage_feature_response import AmICitedUsageFeatureResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedUsageFeatureResponse from a JSON string
am_i_cited_usage_feature_response_instance = AmICitedUsageFeatureResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedUsageFeatureResponse.to_json())

# convert the object into a dict
am_i_cited_usage_feature_response_dict = am_i_cited_usage_feature_response_instance.to_dict()
# create an instance of AmICitedUsageFeatureResponse from a dict
am_i_cited_usage_feature_response_from_dict = AmICitedUsageFeatureResponse.from_dict(am_i_cited_usage_feature_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


