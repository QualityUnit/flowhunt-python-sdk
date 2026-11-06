# AmICitedDecayConfidenceResponse

How far to trust one row's decomposition.  ``fallback_level`` is the rung of the curve's fallback ladder the expectation came from: a row measured against its own directory's curve and one measured against the whole site's look identical once rendered and are not equally trustworthy. Null when no curve covered the row's rank.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**min_period_clicks** | **int** |  | 
**fallback_level** | [**CtrCurveLevel**](CtrCurveLevel.md) |  | [optional] 
**sample_impressions** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_decay_confidence_response import AmICitedDecayConfidenceResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedDecayConfidenceResponse from a JSON string
am_i_cited_decay_confidence_response_instance = AmICitedDecayConfidenceResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedDecayConfidenceResponse.to_json())

# convert the object into a dict
am_i_cited_decay_confidence_response_dict = am_i_cited_decay_confidence_response_instance.to_dict()
# create an instance of AmICitedDecayConfidenceResponse from a dict
am_i_cited_decay_confidence_response_from_dict = AmICitedDecayConfidenceResponse.from_dict(am_i_cited_decay_confidence_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


