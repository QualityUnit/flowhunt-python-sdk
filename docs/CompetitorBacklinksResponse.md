# CompetitorBacklinksResponse

The stored backlinks of one competitor (#11428).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**state** | **str** |  | 
**competitor** | **str** |  | 
**fetched_at** | **str** |  | [optional] 
**previous_fetched_at** | **str** |  | [optional] 
**summary** | [**CompetitorBacklinkSummarySchema**](CompetitorBacklinkSummarySchema.md) |  | [optional] 
**sites_total** | **int** | Referring sites in the index | [optional] [default to 0]
**links_total** | **int** | Backlinks in the index | [optional] [default to 0]
**sites_limit** | **int** |  | 
**links_limit** | **int** |  | 
**sites** | [**List[CompetitorReferringSiteSchema]**](CompetitorReferringSiteSchema.md) |  | [optional] 
**links** | [**List[CompetitorLinkSchema]**](CompetitorLinkSchema.md) |  | [optional] 

## Example

```python
from flowhunt.models.competitor_backlinks_response import CompetitorBacklinksResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CompetitorBacklinksResponse from a JSON string
competitor_backlinks_response_instance = CompetitorBacklinksResponse.from_json(json)
# print the JSON string representation of the object
print(CompetitorBacklinksResponse.to_json())

# convert the object into a dict
competitor_backlinks_response_dict = competitor_backlinks_response_instance.to_dict()
# create an instance of CompetitorBacklinksResponse from a dict
competitor_backlinks_response_from_dict = CompetitorBacklinksResponse.from_dict(competitor_backlinks_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


