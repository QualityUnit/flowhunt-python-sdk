# BingWMTCrawlIssueResponse

One URL and the crawl issues Bing reports for it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | [optional] 
**issues** | **List[str]** |  | [optional] [default to []]
**http_code** | **int** |  | [optional] 
**in_links** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.bing_wmt_crawl_issue_response import BingWMTCrawlIssueResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BingWMTCrawlIssueResponse from a JSON string
bing_wmt_crawl_issue_response_instance = BingWMTCrawlIssueResponse.from_json(json)
# print the JSON string representation of the object
print(BingWMTCrawlIssueResponse.to_json())

# convert the object into a dict
bing_wmt_crawl_issue_response_dict = bing_wmt_crawl_issue_response_instance.to_dict()
# create an instance of BingWMTCrawlIssueResponse from a dict
bing_wmt_crawl_issue_response_from_dict = BingWMTCrawlIssueResponse.from_dict(bing_wmt_crawl_issue_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


