# CommonCrawlFootprintPointSchema

One host's captured-URL count in one published Common Crawl index.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**index_id** | **str** |  | [optional] [default to '']
**index_name** | **str** |  | [optional] [default to '']
**index_from** | **str** |  | [optional] 
**index_status** | **str** |  | [optional] [default to 'not_checked']
**capture_count** | **int** |  | [optional] [default to 0]
**capture_count_capped** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.common_crawl_footprint_point_schema import CommonCrawlFootprintPointSchema

# TODO update the JSON string below
json = "{}"
# create an instance of CommonCrawlFootprintPointSchema from a JSON string
common_crawl_footprint_point_schema_instance = CommonCrawlFootprintPointSchema.from_json(json)
# print the JSON string representation of the object
print(CommonCrawlFootprintPointSchema.to_json())

# convert the object into a dict
common_crawl_footprint_point_schema_dict = common_crawl_footprint_point_schema_instance.to_dict()
# create an instance of CommonCrawlFootprintPointSchema from a dict
common_crawl_footprint_point_schema_from_dict = CommonCrawlFootprintPointSchema.from_dict(common_crawl_footprint_point_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


