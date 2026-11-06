# BingWMTCrawlIssuesResponse

Live crawl issues for the mapped Bing site.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[BingWMTCrawlIssueResponse]**](BingWMTCrawlIssueResponse.md) |  | 

## Example

```python
from flowhunt.models.bing_wmt_crawl_issues_response import BingWMTCrawlIssuesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BingWMTCrawlIssuesResponse from a JSON string
bing_wmt_crawl_issues_response_instance = BingWMTCrawlIssuesResponse.from_json(json)
# print the JSON string representation of the object
print(BingWMTCrawlIssuesResponse.to_json())

# convert the object into a dict
bing_wmt_crawl_issues_response_dict = bing_wmt_crawl_issues_response_instance.to_dict()
# create an instance of BingWMTCrawlIssuesResponse from a dict
bing_wmt_crawl_issues_response_from_dict = BingWMTCrawlIssuesResponse.from_dict(bing_wmt_crawl_issues_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


