# WinningPassageSchema

The element of a page most aligned with the prompt.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**text** | **str** |  | 
**similarity** | **float** |  | 

## Example

```python
from flowhunt.models.winning_passage_schema import WinningPassageSchema

# TODO update the JSON string below
json = "{}"
# create an instance of WinningPassageSchema from a JSON string
winning_passage_schema_instance = WinningPassageSchema.from_json(json)
# print the JSON string representation of the object
print(WinningPassageSchema.to_json())

# convert the object into a dict
winning_passage_schema_dict = winning_passage_schema_instance.to_dict()
# create an instance of WinningPassageSchema from a dict
winning_passage_schema_from_dict = WinningPassageSchema.from_dict(winning_passage_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


