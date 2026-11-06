# AmICitedCompetitorVelocityResponse

Window bounds, host summaries and paged section velocity.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**own_host** | **str** |  | 
**days** | **int** |  | 
**since** | **date** |  | 
**until** | **date** |  | 
**depth** | **int** |  | 
**hosts** | [**List[CompetitorVelocityHostSchema]**](CompetitorVelocityHostSchema.md) |  | [optional] 
**sections** | [**List[CompetitorVelocitySectionSchema]**](CompetitorVelocitySectionSchema.md) |  | [optional] 
**sections_total** | **int** |  | 
**warnings** | **List[str]** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_competitor_velocity_response import AmICitedCompetitorVelocityResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedCompetitorVelocityResponse from a JSON string
am_i_cited_competitor_velocity_response_instance = AmICitedCompetitorVelocityResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedCompetitorVelocityResponse.to_json())

# convert the object into a dict
am_i_cited_competitor_velocity_response_dict = am_i_cited_competitor_velocity_response_instance.to_dict()
# create an instance of AmICitedCompetitorVelocityResponse from a dict
am_i_cited_competitor_velocity_response_from_dict = AmICitedCompetitorVelocityResponse.from_dict(am_i_cited_competitor_velocity_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


