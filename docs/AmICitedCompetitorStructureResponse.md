# AmICitedCompetitorStructureResponse

Structural host summaries and paged competitor section gaps.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**own_host** | **str** |  | 
**depth** | **int** |  | 
**hosts** | [**List[CompetitorStructureHostSchema]**](CompetitorStructureHostSchema.md) |  | [optional] 
**gaps** | [**List[CompetitorStructureGapSchema]**](CompetitorStructureGapSchema.md) |  | [optional] 
**gaps_total** | **int** |  | 
**warnings** | **List[str]** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_competitor_structure_response import AmICitedCompetitorStructureResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedCompetitorStructureResponse from a JSON string
am_i_cited_competitor_structure_response_instance = AmICitedCompetitorStructureResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedCompetitorStructureResponse.to_json())

# convert the object into a dict
am_i_cited_competitor_structure_response_dict = am_i_cited_competitor_structure_response_instance.to_dict()
# create an instance of AmICitedCompetitorStructureResponse from a dict
am_i_cited_competitor_structure_response_from_dict = AmICitedCompetitorStructureResponse.from_dict(am_i_cited_competitor_structure_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


