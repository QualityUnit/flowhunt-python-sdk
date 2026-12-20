# LinkPageLabelsSchema

What the offered page is, how it is written and the search intent it serves.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page_type** | **str** |  | [optional] 
**content_format** | **str** |  | [optional] 
**content_angle** | **str** | Search intent | [optional] 

## Example

```python
from flowhunt.models.link_page_labels_schema import LinkPageLabelsSchema

# TODO update the JSON string below
json = "{}"
# create an instance of LinkPageLabelsSchema from a JSON string
link_page_labels_schema_instance = LinkPageLabelsSchema.from_json(json)
# print the JSON string representation of the object
print(LinkPageLabelsSchema.to_json())

# convert the object into a dict
link_page_labels_schema_dict = link_page_labels_schema_instance.to_dict()
# create an instance of LinkPageLabelsSchema from a dict
link_page_labels_schema_from_dict = LinkPageLabelsSchema.from_dict(link_page_labels_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


