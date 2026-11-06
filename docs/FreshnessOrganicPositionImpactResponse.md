# FreshnessOrganicPositionImpactResponse

Freshness against organic search rank across a domain's own pages.  ``analyzed_urls`` / ``total_urls`` are out of the top pages actually read (capped at the chart's page limit), not the domain's whole URL set.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**analyzed_urls** | **int** |  | [optional] [default to 0]
**total_urls** | **int** |  | [optional] [default to 0]
**coverage** | **float** |  | [optional] [default to 0.0]
**coverage_reasons** | [**FreshnessCoverageReasonsSchema**](FreshnessCoverageReasonsSchema.md) |  | [optional] 
**providers** | **List[str]** |  | 
**points** | [**List[FreshnessOrganicPositionPointSchema]**](FreshnessOrganicPositionPointSchema.md) |  | 

## Example

```python
from flowhunt.models.freshness_organic_position_impact_response import FreshnessOrganicPositionImpactResponse

# TODO update the JSON string below
json = "{}"
# create an instance of FreshnessOrganicPositionImpactResponse from a JSON string
freshness_organic_position_impact_response_instance = FreshnessOrganicPositionImpactResponse.from_json(json)
# print the JSON string representation of the object
print(FreshnessOrganicPositionImpactResponse.to_json())

# convert the object into a dict
freshness_organic_position_impact_response_dict = freshness_organic_position_impact_response_instance.to_dict()
# create an instance of FreshnessOrganicPositionImpactResponse from a dict
freshness_organic_position_impact_response_from_dict = FreshnessOrganicPositionImpactResponse.from_dict(freshness_organic_position_impact_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


