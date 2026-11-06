# CitationAnalysisResponse

Per-prompt coverage-and-gaps payload (Deliverable A).  ``sources`` is the positional list the per-source columns of each coverage row's ``per_source_similarity`` align to.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt** | [**PromptRefSchema**](PromptRefSchema.md) |  | 
**n_sources** | **int** |  | 
**n_skipped** | **int** |  | 
**sources** | [**List[SourceRefSchema]**](SourceRefSchema.md) |  | [optional] [default to []]
**domain_citations** | **Dict[str, int]** |  | [optional] 
**domain_avg_position** | **Dict[str, float]** |  | [optional] 
**domain_web_vitals** | [**Dict[str, AmICitedSourceWebVitals]**](AmICitedSourceWebVitals.md) |  | [optional] 
**prompt_coverage** | [**CoverageRowSchema**](CoverageRowSchema.md) |  | [optional] 
**coverage** | [**List[CoverageRowSchema]**](CoverageRowSchema.md) |  | [optional] [default to []]

## Example

```python
from flowhunt.models.citation_analysis_response import CitationAnalysisResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CitationAnalysisResponse from a JSON string
citation_analysis_response_instance = CitationAnalysisResponse.from_json(json)
# print the JSON string representation of the object
print(CitationAnalysisResponse.to_json())

# convert the object into a dict
citation_analysis_response_dict = citation_analysis_response_instance.to_dict()
# create an instance of CitationAnalysisResponse from a dict
citation_analysis_response_from_dict = CitationAnalysisResponse.from_dict(citation_analysis_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


