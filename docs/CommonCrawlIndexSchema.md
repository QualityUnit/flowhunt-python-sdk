# CommonCrawlIndexSchema

Whether the host is in the latest Common Crawl index.  ``status`` is indexed / not_indexed / not_checked / error. The default says the pair has never been asked — never that the host is absent from the crawl.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** |  | [optional] [default to 'not_checked']
**index_id** | **str** |  | [optional] 
**index_name** | **str** |  | [optional] 
**capture_count** | **int** |  | [optional] [default to 0]
**capture_count_capped** | **bool** |  | [optional] [default to False]
**last_capture_at** | **str** |  | [optional] 
**status_distribution** | **Dict[str, int]** |  | [optional] 
**error** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.common_crawl_index_schema import CommonCrawlIndexSchema

# TODO update the JSON string below
json = "{}"
# create an instance of CommonCrawlIndexSchema from a JSON string
common_crawl_index_schema_instance = CommonCrawlIndexSchema.from_json(json)
# print the JSON string representation of the object
print(CommonCrawlIndexSchema.to_json())

# convert the object into a dict
common_crawl_index_schema_dict = common_crawl_index_schema_instance.to_dict()
# create an instance of CommonCrawlIndexSchema from a dict
common_crawl_index_schema_from_dict = CommonCrawlIndexSchema.from_dict(common_crawl_index_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


