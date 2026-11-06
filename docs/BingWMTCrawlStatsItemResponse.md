# BingWMTCrawlStatsItemResponse

One Bing crawl statistics record.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **str** |  | [optional] 
**crawled_pages** | **int** |  | [optional] 
**crawl_errors** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.bing_wmt_crawl_stats_item_response import BingWMTCrawlStatsItemResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BingWMTCrawlStatsItemResponse from a JSON string
bing_wmt_crawl_stats_item_response_instance = BingWMTCrawlStatsItemResponse.from_json(json)
# print the JSON string representation of the object
print(BingWMTCrawlStatsItemResponse.to_json())

# convert the object into a dict
bing_wmt_crawl_stats_item_response_dict = bing_wmt_crawl_stats_item_response_instance.to_dict()
# create an instance of BingWMTCrawlStatsItemResponse from a dict
bing_wmt_crawl_stats_item_response_from_dict = BingWMTCrawlStatsItemResponse.from_dict(bing_wmt_crawl_stats_item_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


