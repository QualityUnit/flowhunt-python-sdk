# AmICitedCompetitorResponse

Response payload representing a single AmICited competitor.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**competitor_id** | **str** |  | 
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**competitor_name** | **str** |  | 
**competitor_domain** | **str** |  | [optional] 
**competitor_domain_id** | **str** |  | [optional] 
**is_active** | **bool** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**web_vitals** | [**AmICitedSourceWebVitals**](AmICitedSourceWebVitals.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_competitor_response import AmICitedCompetitorResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedCompetitorResponse from a JSON string
am_i_cited_competitor_response_instance = AmICitedCompetitorResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedCompetitorResponse.to_json())

# convert the object into a dict
am_i_cited_competitor_response_dict = am_i_cited_competitor_response_instance.to_dict()
# create an instance of AmICitedCompetitorResponse from a dict
am_i_cited_competitor_response_from_dict = AmICitedCompetitorResponse.from_dict(am_i_cited_competitor_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


