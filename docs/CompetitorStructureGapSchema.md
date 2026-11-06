# CompetitorStructureGapSchema

A competitor section with no matching token in the customer's sections.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **str** |  | 
**path** | **str** |  | 
**depth** | **int** |  | 
**url_count** | **int** |  | 
**median_lastmod_age_days** | **float** |  | [optional] 
**fresh_share** | **float** |  | [optional] 
**unmatched_terms** | **List[str]** |  | [optional] 

## Example

```python
from flowhunt.models.competitor_structure_gap_schema import CompetitorStructureGapSchema

# TODO update the JSON string below
json = "{}"
# create an instance of CompetitorStructureGapSchema from a JSON string
competitor_structure_gap_schema_instance = CompetitorStructureGapSchema.from_json(json)
# print the JSON string representation of the object
print(CompetitorStructureGapSchema.to_json())

# convert the object into a dict
competitor_structure_gap_schema_dict = competitor_structure_gap_schema_instance.to_dict()
# create an instance of CompetitorStructureGapSchema from a dict
competitor_structure_gap_schema_from_dict = CompetitorStructureGapSchema.from_dict(competitor_structure_gap_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


