# LinkRunSchema

One apply or removal pass over a domain's shop, with its tallies.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **str** |  | 
**domain_id** | **str** |  | 
**kind** | **str** |  | 
**status** | **str** |  | 
**scanned** | **int** |  | 
**changed** | **int** |  | 
**links_added** | **int** |  | 
**links_removed** | **int** |  | 
**failed** | **int** |  | 
**snapshot_id** | **str** |  | [optional] 
**processed** | **int** |  | [optional] [default to 0]
**skipped** | **int** |  | [optional] [default to 0]
**zero_matches** | **int** |  | [optional] [default to 0]
**truncated** | **int** |  | [optional] [default to 0]
**error** | **str** |  | [optional] 
**page_source** | **str** |  | [optional] 
**started_at** | **str** |  | 
**finished_at** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.link_run_schema import LinkRunSchema

# TODO update the JSON string below
json = "{}"
# create an instance of LinkRunSchema from a JSON string
link_run_schema_instance = LinkRunSchema.from_json(json)
# print the JSON string representation of the object
print(LinkRunSchema.to_json())

# convert the object into a dict
link_run_schema_dict = link_run_schema_instance.to_dict()
# create an instance of LinkRunSchema from a dict
link_run_schema_from_dict = LinkRunSchema.from_dict(link_run_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


