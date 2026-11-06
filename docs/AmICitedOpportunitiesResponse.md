# AmICitedOpportunitiesResponse

Source summaries and ranked findings in one common recovery unit.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**OpportunityDateRange**](OpportunityDateRange.md) |  | 
**unit** | **str** |  | 
**sample_limit** | **int** |  | 
**types** | [**List[OpportunityTypeSummary]**](OpportunityTypeSummary.md) |  | 
**items** | [**List[RankedOpportunity]**](RankedOpportunity.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_opportunities_response import AmICitedOpportunitiesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedOpportunitiesResponse from a JSON string
am_i_cited_opportunities_response_instance = AmICitedOpportunitiesResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedOpportunitiesResponse.to_json())

# convert the object into a dict
am_i_cited_opportunities_response_dict = am_i_cited_opportunities_response_instance.to_dict()
# create an instance of AmICitedOpportunitiesResponse from a dict
am_i_cited_opportunities_response_from_dict = AmICitedOpportunitiesResponse.from_dict(am_i_cited_opportunities_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


