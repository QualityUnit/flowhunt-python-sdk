# RankingSwingItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keyword** | **str** |  | 
**page** | **str** |  | 
**days** | **int** |  | 
**hours** | **int** |  | 
**impressions** | **int** |  | 
**clicks** | **int** |  | 
**average_position** | **float** |  | 
**average_daily_range** | **float** |  | 
**max_daily_range** | **float** |  | 
**best_position** | **float** |  | 
**worst_position** | **float** |  | 
**ctr_best_hours** | **float** |  | [optional] 
**ctr_worst_hours** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.ranking_swing_item import RankingSwingItem

# TODO update the JSON string below
json = "{}"
# create an instance of RankingSwingItem from a JSON string
ranking_swing_item_instance = RankingSwingItem.from_json(json)
# print the JSON string representation of the object
print(RankingSwingItem.to_json())

# convert the object into a dict
ranking_swing_item_dict = ranking_swing_item_instance.to_dict()
# create an instance of RankingSwingItem from a dict
ranking_swing_item_from_dict = RankingSwingItem.from_dict(ranking_swing_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


