# UiElementAssistantRequest

Start the UI element assistant for one UI Element node of a flow.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**flow_id** | **str** | The flow whose UI Element is edited. | 
**instruction** | **str** | What the element should show, or what to change in it. | 
**current_element** | **Dict[str, object]** | The element the node holds now, to be edited. | [optional] 
**variables** | [**List[UiElementAssistantVariable]**](UiElementAssistantVariable.md) | Flow variables the element may reference. | [optional] 

## Example

```python
from flowhunt.models.ui_element_assistant_request import UiElementAssistantRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UiElementAssistantRequest from a JSON string
ui_element_assistant_request_instance = UiElementAssistantRequest.from_json(json)
# print the JSON string representation of the object
print(UiElementAssistantRequest.to_json())

# convert the object into a dict
ui_element_assistant_request_dict = ui_element_assistant_request_instance.to_dict()
# create an instance of UiElementAssistantRequest from a dict
ui_element_assistant_request_from_dict = UiElementAssistantRequest.from_dict(ui_element_assistant_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


