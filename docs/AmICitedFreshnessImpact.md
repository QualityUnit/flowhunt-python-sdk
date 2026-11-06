# AmICitedFreshnessImpact

Cited-page freshness against citation position, with its coverage.  A *correlation*, not a causal claim: an actively maintained site plausibly produces both fresher pages and better citations. ``coverage`` says how much of the cited set has actually been analyzed, so a thin sample is visible.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bands** | [**List[AmICitedFreshnessBand]**](AmICitedFreshnessBand.md) |  | 
**points** | [**List[AmICitedFreshnessPoint]**](AmICitedFreshnessPoint.md) |  | [optional] 
**analyzed_urls** | **int** |  | 
**total_urls** | **int** |  | 
**coverage** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_freshness_impact import AmICitedFreshnessImpact

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedFreshnessImpact from a JSON string
am_i_cited_freshness_impact_instance = AmICitedFreshnessImpact.from_json(json)
# print the JSON string representation of the object
print(AmICitedFreshnessImpact.to_json())

# convert the object into a dict
am_i_cited_freshness_impact_dict = am_i_cited_freshness_impact_instance.to_dict()
# create an instance of AmICitedFreshnessImpact from a dict
am_i_cited_freshness_impact_from_dict = AmICitedFreshnessImpact.from_dict(am_i_cited_freshness_impact_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


