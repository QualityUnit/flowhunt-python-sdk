# CompareUrlResponse

Full \"Compare any URL\" report payload (Deliverable B).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target_url** | **str** |  | 
**ok** | **bool** |  | 
**cited_ready** | **bool** |  | [optional] [default to True]
**n_elements** | **int** |  | 
**distance_to_citation** | [**DistanceToCitationSchema**](DistanceToCitationSchema.md) |  | [optional] 
**nearest_rival** | [**NearestRivalSchema**](NearestRivalSchema.md) |  | [optional] 
**coverage** | [**List[CompareCoverageRowSchema]**](CompareCoverageRowSchema.md) |  | [optional] [default to []]
**page_fit** | [**PageFitSchema**](PageFitSchema.md) |  | [optional] 
**missing_angles** | [**List[MissingAngleSchema]**](MissingAngleSchema.md) |  | [optional] [default to []]
**winning_passage** | [**WinningPassageSchema**](WinningPassageSchema.md) |  | [optional] 
**citation_readiness** | **float** |  | 

## Example

```python
from flowhunt.models.compare_url_response import CompareUrlResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CompareUrlResponse from a JSON string
compare_url_response_instance = CompareUrlResponse.from_json(json)
# print the JSON string representation of the object
print(CompareUrlResponse.to_json())

# convert the object into a dict
compare_url_response_dict = compare_url_response_instance.to_dict()
# create an instance of CompareUrlResponse from a dict
compare_url_response_from_dict = CompareUrlResponse.from_dict(compare_url_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


