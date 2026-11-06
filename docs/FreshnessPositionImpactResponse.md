# FreshnessPositionImpactResponse

Freshness against citation rank across every cited URL of a domain.  ``hosts`` is every host present in ``points``, so the chart can offer a side filter without deriving it and disagreeing on ordering.  ``analyzed_urls`` / ``total_urls`` say how much of the cited set the dots represent: nine dots mean something different out of ten cited pages than out of four hundred.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**analyzed_urls** | **int** |  | [optional] [default to 0]
**total_urls** | **int** |  | [optional] [default to 0]
**coverage** | **float** |  | [optional] [default to 0.0]
**coverage_reasons** | [**FreshnessCoverageReasonsSchema**](FreshnessCoverageReasonsSchema.md) |  | [optional] 
**own_host** | **str** |  | 
**hosts** | **List[str]** |  | 
**points** | [**List[FreshnessPositionPointSchema]**](FreshnessPositionPointSchema.md) |  | 

## Example

```python
from flowhunt.models.freshness_position_impact_response import FreshnessPositionImpactResponse

# TODO update the JSON string below
json = "{}"
# create an instance of FreshnessPositionImpactResponse from a JSON string
freshness_position_impact_response_instance = FreshnessPositionImpactResponse.from_json(json)
# print the JSON string representation of the object
print(FreshnessPositionImpactResponse.to_json())

# convert the object into a dict
freshness_position_impact_response_dict = freshness_position_impact_response_instance.to_dict()
# create an instance of FreshnessPositionImpactResponse from a dict
freshness_position_impact_response_from_dict = FreshnessPositionImpactResponse.from_dict(freshness_position_impact_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


