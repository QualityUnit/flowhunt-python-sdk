# AmICitedCompetitorEntry

A competitor domain's share-of-voice with its prior-period value.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_name** | **str** |  | 
**domain** | **str** |  | [optional] 
**mentions** | **int** |  | 
**share** | **float** |  | 
**prev_share** | **float** |  | [optional] 
**is_you** | **bool** |  | 
**web_vitals** | [**AmICitedSourceWebVitals**](AmICitedSourceWebVitals.md) |  | [optional] 
**products** | [**List[AmICitedCompetitorProduct]**](AmICitedCompetitorProduct.md) |  | [optional] [default to []]
**entity_type** | **str** |  | [optional] 
**suggestable** | **bool** |  | [optional] [default to True]

## Example

```python
from flowhunt.models.am_i_cited_competitor_entry import AmICitedCompetitorEntry

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedCompetitorEntry from a JSON string
am_i_cited_competitor_entry_instance = AmICitedCompetitorEntry.from_json(json)
# print the JSON string representation of the object
print(AmICitedCompetitorEntry.to_json())

# convert the object into a dict
am_i_cited_competitor_entry_dict = am_i_cited_competitor_entry_instance.to_dict()
# create an instance of AmICitedCompetitorEntry from a dict
am_i_cited_competitor_entry_from_dict = AmICitedCompetitorEntry.from_dict(am_i_cited_competitor_entry_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


