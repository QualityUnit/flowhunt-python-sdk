# CompetitorBacklinkLookupsResponse

The stored competitor backlink lookups and competitors to look up.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**lookups** | [**List[CompetitorBacklinkLookupSchema]**](CompetitorBacklinkLookupSchema.md) |  | [optional] 
**suggestions** | **List[str]** | The domain&#39;s saved competitors | [optional] 
**stored_limit** | **int** | Competitors kept; the oldest is dropped | 
**lookup_cost** | **int** | Backlink lookups one run is charged | 

## Example

```python
from flowhunt.models.competitor_backlink_lookups_response import CompetitorBacklinkLookupsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CompetitorBacklinkLookupsResponse from a JSON string
competitor_backlink_lookups_response_instance = CompetitorBacklinkLookupsResponse.from_json(json)
# print the JSON string representation of the object
print(CompetitorBacklinkLookupsResponse.to_json())

# convert the object into a dict
competitor_backlink_lookups_response_dict = competitor_backlink_lookups_response_instance.to_dict()
# create an instance of CompetitorBacklinkLookupsResponse from a dict
competitor_backlink_lookups_response_from_dict = CompetitorBacklinkLookupsResponse.from_dict(competitor_backlink_lookups_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


