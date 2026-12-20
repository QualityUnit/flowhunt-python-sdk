# CompetitorGapResponse

The stored competitor gap of a domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**state** | **str** |  | 
**fetched_at** | **str** |  | [optional] 
**competitors** | **List[str]** |  | [optional] 
**rows** | [**List[CompetitorGapRowSchema]**](CompetitorGapRowSchema.md) |  | [optional] 

## Example

```python
from flowhunt.models.competitor_gap_response import CompetitorGapResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CompetitorGapResponse from a JSON string
competitor_gap_response_instance = CompetitorGapResponse.from_json(json)
# print the JSON string representation of the object
print(CompetitorGapResponse.to_json())

# convert the object into a dict
competitor_gap_response_dict = competitor_gap_response_instance.to_dict()
# create an instance of CompetitorGapResponse from a dict
competitor_gap_response_from_dict = CompetitorGapResponse.from_dict(competitor_gap_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


