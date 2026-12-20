# EventWindow


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**clicks** | **float** |  | 
**impressions** | **float** |  | 
**ctr** | **float** |  | [optional] 
**position** | **float** |  | [optional] 
**hours** | **int** |  | 

## Example

```python
from flowhunt.models.event_window import EventWindow

# TODO update the JSON string below
json = "{}"
# create an instance of EventWindow from a JSON string
event_window_instance = EventWindow.from_json(json)
# print the JSON string representation of the object
print(EventWindow.to_json())

# convert the object into a dict
event_window_dict = event_window_instance.to_dict()
# create an instance of EventWindow from a dict
event_window_from_dict = EventWindow.from_dict(event_window_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


