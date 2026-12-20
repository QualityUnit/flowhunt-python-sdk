# RankingsInsight


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start_date** | **date** |  | 
**end_date** | **date** |  | 
**report** | **str** |  | 
**rows** | [**List[RankingSwingItem]**](RankingSwingItem.md) |  | 

## Example

```python
from flowhunt.models.rankings_insight import RankingsInsight

# TODO update the JSON string below
json = "{}"
# create an instance of RankingsInsight from a JSON string
rankings_insight_instance = RankingsInsight.from_json(json)
# print the JSON string representation of the object
print(RankingsInsight.to_json())

# convert the object into a dict
rankings_insight_dict = rankings_insight_instance.to_dict()
# create an instance of RankingsInsight from a dict
rankings_insight_from_dict = RankingsInsight.from_dict(rankings_insight_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


