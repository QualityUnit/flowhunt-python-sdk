# PageFitSchema

Structural diagnostics for the target page.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title_h1_alignment** | **float** |  | [optional] 
**section_coherence** | **float** |  | 
**drifty_headers** | [**List[DriftyHeaderSchema]**](DriftyHeaderSchema.md) |  | [optional] [default to []]
**keyword_by_element** | **Dict[str, Dict[str, int]]** |  | [optional] 

## Example

```python
from flowhunt.models.page_fit_schema import PageFitSchema

# TODO update the JSON string below
json = "{}"
# create an instance of PageFitSchema from a JSON string
page_fit_schema_instance = PageFitSchema.from_json(json)
# print the JSON string representation of the object
print(PageFitSchema.to_json())

# convert the object into a dict
page_fit_schema_dict = page_fit_schema_instance.to_dict()
# create an instance of PageFitSchema from a dict
page_fit_schema_from_dict = PageFitSchema.from_dict(page_fit_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


