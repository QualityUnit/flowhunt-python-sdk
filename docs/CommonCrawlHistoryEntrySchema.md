# CommonCrawlHistoryEntrySchema

One published index's verdict — a single point on the footprint timeline.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**index_id** | **str** |  | [optional] [default to '']
**index_name** | **str** |  | [optional] [default to '']
**index_from** | **str** |  | [optional] 
**index_status** | **str** |  | [optional] [default to 'not_checked']
**capture_count** | **int** |  | [optional] [default to 0]
**capture_count_capped** | **bool** |  | [optional] [default to False]
**last_capture_at** | **str** |  | [optional] 
**unique_url_count** | **int** |  | [optional] [default to 0]
**unique_digest_count** | **int** |  | [optional] [default to 0]
**html_count** | **int** |  | [optional] [default to 0]
**total_bytes** | **int** |  | [optional] [default to 0]
**median_bytes** | **int** |  | [optional] [default to 0]
**status_distribution** | **Dict[str, int]** |  | [optional] 
**mime_distribution** | **Dict[str, int]** |  | [optional] 
**language_distribution** | **Dict[str, int]** |  | [optional] 

## Example

```python
from flowhunt.models.common_crawl_history_entry_schema import CommonCrawlHistoryEntrySchema

# TODO update the JSON string below
json = "{}"
# create an instance of CommonCrawlHistoryEntrySchema from a JSON string
common_crawl_history_entry_schema_instance = CommonCrawlHistoryEntrySchema.from_json(json)
# print the JSON string representation of the object
print(CommonCrawlHistoryEntrySchema.to_json())

# convert the object into a dict
common_crawl_history_entry_schema_dict = common_crawl_history_entry_schema_instance.to_dict()
# create an instance of CommonCrawlHistoryEntrySchema from a dict
common_crawl_history_entry_schema_from_dict = CommonCrawlHistoryEntrySchema.from_dict(common_crawl_history_entry_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


