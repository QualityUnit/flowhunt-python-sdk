# CitedProspectSchema

A third-party page the AI assistants cited for the domain's prompts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**host** | **str** |  | 
**citations** | **int** |  | 
**prompts** | **int** |  | 
**providers** | **List[str]** |  | [optional] 
**answers_without_us** | **int** | Answers that cited this page and none of the domain&#39;s hosts | 
**last_cited_at** | **str** |  | [optional] 
**has_backlink** | **bool** | A live monitored link from this site | 
**partner** | [**PartnerRefSchema**](PartnerRefSchema.md) |  | [optional] 

## Example

```python
from flowhunt.models.cited_prospect_schema import CitedProspectSchema

# TODO update the JSON string below
json = "{}"
# create an instance of CitedProspectSchema from a JSON string
cited_prospect_schema_instance = CitedProspectSchema.from_json(json)
# print the JSON string representation of the object
print(CitedProspectSchema.to_json())

# convert the object into a dict
cited_prospect_schema_dict = cited_prospect_schema_instance.to_dict()
# create an instance of CitedProspectSchema from a dict
cited_prospect_schema_from_dict = CitedProspectSchema.from_dict(cited_prospect_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


