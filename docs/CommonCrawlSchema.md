# CommonCrawlSchema

Common Crawl crawlability + index presence for the domain origin.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reachability** | [**CommonCrawlReachabilitySchema**](CommonCrawlReachabilitySchema.md) |  | [optional] 
**index** | [**CommonCrawlIndexSchema**](CommonCrawlIndexSchema.md) |  | [optional] 
**history** | [**List[CommonCrawlHistoryEntrySchema]**](CommonCrawlHistoryEntrySchema.md) |  | [optional] [default to []]

## Example

```python
from flowhunt.models.common_crawl_schema import CommonCrawlSchema

# TODO update the JSON string below
json = "{}"
# create an instance of CommonCrawlSchema from a JSON string
common_crawl_schema_instance = CommonCrawlSchema.from_json(json)
# print the JSON string representation of the object
print(CommonCrawlSchema.to_json())

# convert the object into a dict
common_crawl_schema_dict = common_crawl_schema_instance.to_dict()
# create an instance of CommonCrawlSchema from a dict
common_crawl_schema_from_dict = CommonCrawlSchema.from_dict(common_crawl_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


