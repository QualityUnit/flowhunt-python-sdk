# CommonCrawlReachabilitySchema

CCBot's live homepage fetch, classified against the baseline UA.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** |  | [optional] [default to 'site_error']
**robots_allowed** | **bool** |  | [optional] [default to True]
**http_status** | **int** |  | [optional] 
**final_url** | **str** |  | [optional] 
**is_challenge** | **bool** |  | [optional] [default to False]
**elapsed_ms** | **int** |  | [optional] 
**baseline_status** | **int** |  | [optional] 
**error** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.common_crawl_reachability_schema import CommonCrawlReachabilitySchema

# TODO update the JSON string below
json = "{}"
# create an instance of CommonCrawlReachabilitySchema from a JSON string
common_crawl_reachability_schema_instance = CommonCrawlReachabilitySchema.from_json(json)
# print the JSON string representation of the object
print(CommonCrawlReachabilitySchema.to_json())

# convert the object into a dict
common_crawl_reachability_schema_dict = common_crawl_reachability_schema_instance.to_dict()
# create an instance of CommonCrawlReachabilitySchema from a dict
common_crawl_reachability_schema_from_dict = CommonCrawlReachabilitySchema.from_dict(common_crawl_reachability_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


