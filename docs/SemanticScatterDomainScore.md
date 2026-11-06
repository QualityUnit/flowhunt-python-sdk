# SemanticScatterDomainScore

Read-time weighted position score for one host on a prompt's scatter.  Computed per request from the citations for the prompt's plotted hosts over the selected day range (see ``app.application.amicited.semantic_map.scoring``) — never persisted into the map blob, so a stale map still shows fresh rankings. The whole ``domains`` array is optional on the wire, so older cached payloads and the domain-wide map render unchanged when it is absent.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **str** |  | 
**score** | **float** |  | 
**citation_score** | **float** |  | 
**mention_score** | **float** |  | [optional] 
**score_version** | **str** |  | 
**citations** | **int** |  | 
**cited_runs** | **int** |  | 
**total_runs** | **int** |  | 
**best_position** | **int** |  | [optional] 
**median_position** | **float** |  | [optional] 
**position_inferred** | **bool** |  | [optional] [default to False]
**last_cited_at** | **str** |  | [optional] 
**providers** | **List[str]** |  | [optional] 
**you** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.semantic_scatter_domain_score import SemanticScatterDomainScore

# TODO update the JSON string below
json = "{}"
# create an instance of SemanticScatterDomainScore from a JSON string
semantic_scatter_domain_score_instance = SemanticScatterDomainScore.from_json(json)
# print the JSON string representation of the object
print(SemanticScatterDomainScore.to_json())

# convert the object into a dict
semantic_scatter_domain_score_dict = semantic_scatter_domain_score_instance.to_dict()
# create an instance of SemanticScatterDomainScore from a dict
semantic_scatter_domain_score_from_dict = SemanticScatterDomainScore.from_dict(semantic_scatter_domain_score_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


