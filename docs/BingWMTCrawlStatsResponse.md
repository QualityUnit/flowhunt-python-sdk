# BingWMTCrawlStatsResponse

Live crawl statistics for the mapped Bing site.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[BingWMTCrawlStatsItemResponse]**](BingWMTCrawlStatsItemResponse.md) |  | 

## Example

```python
from flowhunt.models.bing_wmt_crawl_stats_response import BingWMTCrawlStatsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BingWMTCrawlStatsResponse from a JSON string
bing_wmt_crawl_stats_response_instance = BingWMTCrawlStatsResponse.from_json(json)
# print the JSON string representation of the object
print(BingWMTCrawlStatsResponse.to_json())

# convert the object into a dict
bing_wmt_crawl_stats_response_dict = bing_wmt_crawl_stats_response_instance.to_dict()
# create an instance of BingWMTCrawlStatsResponse from a dict
bing_wmt_crawl_stats_response_from_dict = BingWMTCrawlStatsResponse.from_dict(bing_wmt_crawl_stats_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


