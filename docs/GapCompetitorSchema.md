# GapCompetitorSchema

Backlinks one referring domain gives one competitor.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**competitor** | **str** |  | 
**backlinks** | **int** |  | 

## Example

```python
from flowhunt.models.gap_competitor_schema import GapCompetitorSchema

# TODO update the JSON string below
json = "{}"
# create an instance of GapCompetitorSchema from a JSON string
gap_competitor_schema_instance = GapCompetitorSchema.from_json(json)
# print the JSON string representation of the object
print(GapCompetitorSchema.to_json())

# convert the object into a dict
gap_competitor_schema_dict = gap_competitor_schema_instance.to_dict()
# create an instance of GapCompetitorSchema from a dict
gap_competitor_schema_from_dict = GapCompetitorSchema.from_dict(gap_competitor_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


