# LinkContentMatchSchema

How close the offered page's text is to one of our priority pages.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target_id** | **str** |  | 
**similarity** | **float** | Whole-page text similarity, 0 to 1 | 
**passage_similarity** | **float** | Similarity of the closest passage pair, 0 to 1 | [optional] 
**source_passage** | **str** | The offered page&#39;s passage closest to our page | [optional] 
**target_passage** | **str** | Our page&#39;s passage closest to the offered page | [optional] 

## Example

```python
from flowhunt.models.link_content_match_schema import LinkContentMatchSchema

# TODO update the JSON string below
json = "{}"
# create an instance of LinkContentMatchSchema from a JSON string
link_content_match_schema_instance = LinkContentMatchSchema.from_json(json)
# print the JSON string representation of the object
print(LinkContentMatchSchema.to_json())

# convert the object into a dict
link_content_match_schema_dict = link_content_match_schema_instance.to_dict()
# create an instance of LinkContentMatchSchema from a dict
link_content_match_schema_from_dict = LinkContentMatchSchema.from_dict(link_content_match_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


