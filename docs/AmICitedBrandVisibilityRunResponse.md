# AmICitedBrandVisibilityRunResponse

A free Brand Visibility report — the same shape while running and done.  The initiate endpoint returns it in ``pending`` with every provider row parked, and the poll endpoint returns the same document as it fills in, so the client renders one view from one schema throughout.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **str** |  | 
**workspace_id** | **str** |  | 
**website** | **str** |  | 
**brand_name** | **str** |  | 
**domain** | **str** |  | 
**status** | **str** |  | 
**providers** | [**List[ProviderVisibilitySchema]**](ProviderVisibilitySchema.md) |  | 
**competitive_landscape** | [**List[CompetitorMentionSchema]**](CompetitorMentionSchema.md) |  | [optional] 
**error** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_brand_visibility_run_response import AmICitedBrandVisibilityRunResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedBrandVisibilityRunResponse from a JSON string
am_i_cited_brand_visibility_run_response_instance = AmICitedBrandVisibilityRunResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedBrandVisibilityRunResponse.to_json())

# convert the object into a dict
am_i_cited_brand_visibility_run_response_dict = am_i_cited_brand_visibility_run_response_instance.to_dict()
# create an instance of AmICitedBrandVisibilityRunResponse from a dict
am_i_cited_brand_visibility_run_response_from_dict = AmICitedBrandVisibilityRunResponse.from_dict(am_i_cited_brand_visibility_run_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


