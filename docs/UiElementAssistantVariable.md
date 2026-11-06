# UiElementAssistantVariable

A flow variable the element may reference, with the shape of its value.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Without braces. | 
**description** | **str** |  | [optional] [default to '']
**is_list** | **bool** | The value is a list of items. | [optional] [default to False]
**fields** | **List[str]** | Dotted paths inside the value, or inside one item of a list. | [optional] 

## Example

```python
from flowhunt.models.ui_element_assistant_variable import UiElementAssistantVariable

# TODO update the JSON string below
json = "{}"
# create an instance of UiElementAssistantVariable from a JSON string
ui_element_assistant_variable_instance = UiElementAssistantVariable.from_json(json)
# print the JSON string representation of the object
print(UiElementAssistantVariable.to_json())

# convert the object into a dict
ui_element_assistant_variable_dict = ui_element_assistant_variable_instance.to_dict()
# create an instance of UiElementAssistantVariable from a dict
ui_element_assistant_variable_from_dict = UiElementAssistantVariable.from_dict(ui_element_assistant_variable_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


