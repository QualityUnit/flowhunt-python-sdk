# AmICitedUnifiedPageResponse

Organic and paid metrics for one landing page.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page** | **str** |  | 
**organic** | [**List[AmICitedUnifiedPageOrganicResponse]**](AmICitedUnifiedPageOrganicResponse.md) |  | [optional] 
**paid** | [**List[AmICitedUnifiedPagePaidResponse]**](AmICitedUnifiedPagePaidResponse.md) |  | [optional] 
**value_figures** | [**List[AmICitedUnifiedPageValueFigureResponse]**](AmICitedUnifiedPageValueFigureResponse.md) |  | [optional] 
**visits** | **int** |  | [optional] 
**attributed_conversions** | **int** |  | [optional] 
**authority_score** | **int** |  | [optional] 
**family_impressions** | **int** |  | [optional] 
**family_visits** | **int** |  | [optional] 
**alternates_count** | **int** |  | [optional] 
**page_type** | **str** |  | [optional] 
**content_format** | **str** |  | [optional] 
**content_angle** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_unified_page_response import AmICitedUnifiedPageResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedUnifiedPageResponse from a JSON string
am_i_cited_unified_page_response_instance = AmICitedUnifiedPageResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedUnifiedPageResponse.to_json())

# convert the object into a dict
am_i_cited_unified_page_response_dict = am_i_cited_unified_page_response_instance.to_dict()
# create an instance of AmICitedUnifiedPageResponse from a dict
am_i_cited_unified_page_response_from_dict = AmICitedUnifiedPageResponse.from_dict(am_i_cited_unified_page_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


