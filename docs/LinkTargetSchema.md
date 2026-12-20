# LinkTargetSchema

One priority page with its link counts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target_id** | **str** |  | 
**domain_id** | **str** |  | 
**url** | **str** |  | 
**priority** | [**LinkTargetPriority**](LinkTargetPriority.md) |  | 
**target_links** | **int** |  | 
**max_new_links_per_month** | **int** |  | 
**note** | **str** |  | [optional] 
**live_links** | **int** | Active monitored backlinks to the page | 
**pending_links** | **int** | Agreed links not yet confirmed live | 
**recent_links** | **int** | Live or agreed links dated within the pacing window | 
**created_at** | **str** |  | 
**updated_at** | **str** |  | 

## Example

```python
from flowhunt.models.link_target_schema import LinkTargetSchema

# TODO update the JSON string below
json = "{}"
# create an instance of LinkTargetSchema from a JSON string
link_target_schema_instance = LinkTargetSchema.from_json(json)
# print the JSON string representation of the object
print(LinkTargetSchema.to_json())

# convert the object into a dict
link_target_schema_dict = link_target_schema_instance.to_dict()
# create an instance of LinkTargetSchema from a dict
link_target_schema_from_dict = LinkTargetSchema.from_dict(link_target_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


