# LostLinkSchema

A monitored link that is gone or passes nothing, with who to ask.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backlink_id** | **str** |  | 
**source_url** | **str** |  | 
**destination_url** | **str** |  | 
**status** | **str** |  | 
**reason** | **str** |  | 
**anchor_text** | **str** |  | [optional] 
**rel_attributes** | **List[str]** |  | [optional] 
**issues** | **List[str]** |  | [optional] 
**lost_at** | **str** |  | [optional] 
**clicks** | **int** | Recent organic clicks of the destination page | [optional] 
**partner_id** | **str** |  | [optional] 
**partner_name** | **str** |  | [optional] 
**partner_email** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.lost_link_schema import LostLinkSchema

# TODO update the JSON string below
json = "{}"
# create an instance of LostLinkSchema from a JSON string
lost_link_schema_instance = LostLinkSchema.from_json(json)
# print the JSON string representation of the object
print(LostLinkSchema.to_json())

# convert the object into a dict
lost_link_schema_dict = lost_link_schema_instance.to_dict()
# create an instance of LostLinkSchema from a dict
lost_link_schema_from_dict = LostLinkSchema.from_dict(lost_link_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


