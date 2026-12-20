# KeywordIdeaRow

One keyword idea, ranked by relevance to the seeds before volume.  ``variant_group`` is the idea's words in sorted order: ideas that differ only in word order share it, and only the ``is_primary_variant`` one should be counted, because Google may report the same demand under each.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keyword** | **str** |  | 
**close_variants** | **List[str]** |  | [optional] 
**demand_status** | [**DemandStatus**](DemandStatus.md) |  | 
**avg_monthly_searches** | **int** |  | [optional] 
**monthly_searches** | [**List[PlannerMonth]**](PlannerMonth.md) |  | [optional] 
**competition** | **str** |  | [optional] 
**competition_index** | **int** |  | [optional] 
**low_top_of_page_bid_micros** | **int** |  | [optional] 
**high_top_of_page_bid_micros** | **int** |  | [optional] 
**average_cpc_micros** | **int** |  | [optional] 
**relevance** | **float** |  | 
**variant_group** | **str** |  | 
**is_primary_variant** | **bool** |  | 
**intent** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.keyword_idea_row import KeywordIdeaRow

# TODO update the JSON string below
json = "{}"
# create an instance of KeywordIdeaRow from a JSON string
keyword_idea_row_instance = KeywordIdeaRow.from_json(json)
# print the JSON string representation of the object
print(KeywordIdeaRow.to_json())

# convert the object into a dict
keyword_idea_row_dict = keyword_idea_row_instance.to_dict()
# create an instance of KeywordIdeaRow from a dict
keyword_idea_row_from_dict = KeywordIdeaRow.from_dict(keyword_idea_row_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


