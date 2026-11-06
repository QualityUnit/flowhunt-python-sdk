# SemanticDomainLegendEntry

One row of the domain side-legend, aggregated from title points.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **str** |  | 
**count** | **int** |  | 
**color** | **str** |  | 
**you** | **bool** |  | 
**top** | **bool** |  | 

## Example

```python
from flowhunt.models.semantic_domain_legend_entry import SemanticDomainLegendEntry

# TODO update the JSON string below
json = "{}"
# create an instance of SemanticDomainLegendEntry from a JSON string
semantic_domain_legend_entry_instance = SemanticDomainLegendEntry.from_json(json)
# print the JSON string representation of the object
print(SemanticDomainLegendEntry.to_json())

# convert the object into a dict
semantic_domain_legend_entry_dict = semantic_domain_legend_entry_instance.to_dict()
# create an instance of SemanticDomainLegendEntry from a dict
semantic_domain_legend_entry_from_dict = SemanticDomainLegendEntry.from_dict(semantic_domain_legend_entry_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


