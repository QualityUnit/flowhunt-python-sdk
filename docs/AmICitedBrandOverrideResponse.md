# AmICitedBrandOverrideResponse

One merge or hide of a brand under a tracked domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**override_id** | **str** |  | 
**domain_id** | **str** |  | 
**brand_name** | **str** |  | 
**brand_normalized** | **str** |  | 
**action** | **str** |  | 
**target_name** | **str** |  | [optional] 
**target_normalized** | **str** |  | [optional] 
**created_at** | **datetime** |  | 

## Example

```python
from flowhunt.models.am_i_cited_brand_override_response import AmICitedBrandOverrideResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedBrandOverrideResponse from a JSON string
am_i_cited_brand_override_response_instance = AmICitedBrandOverrideResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedBrandOverrideResponse.to_json())

# convert the object into a dict
am_i_cited_brand_override_response_dict = am_i_cited_brand_override_response_instance.to_dict()
# create an instance of AmICitedBrandOverrideResponse from a dict
am_i_cited_brand_override_response_from_dict = AmICitedBrandOverrideResponse.from_dict(am_i_cited_brand_override_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


