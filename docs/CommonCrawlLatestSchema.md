# CommonCrawlLatestSchema

Everything Common Crawl tells us about a host, from its newest capture.  Taken from the most recent index the host was actually *in*, so the numbers describe a real footprint rather than the zeros of an index it was absent from. ``indexed`` on the row says whether it is still in the latest index.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**index_id** | **str** |  | [optional] [default to '']
**index_name** | **str** |  | [optional] [default to '']
**index_from** | **str** |  | [optional] 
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
from flowhunt.models.common_crawl_latest_schema import CommonCrawlLatestSchema

# TODO update the JSON string below
json = "{}"
# create an instance of CommonCrawlLatestSchema from a JSON string
common_crawl_latest_schema_instance = CommonCrawlLatestSchema.from_json(json)
# print the JSON string representation of the object
print(CommonCrawlLatestSchema.to_json())

# convert the object into a dict
common_crawl_latest_schema_dict = common_crawl_latest_schema_instance.to_dict()
# create an instance of CommonCrawlLatestSchema from a dict
common_crawl_latest_schema_from_dict = CommonCrawlLatestSchema.from_dict(common_crawl_latest_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


