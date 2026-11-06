# AmICitedDowntimeWindow

One merged stretch of site downtime inside the report window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**started_at** | **datetime** |  | 
**ended_at** | **datetime** |  | 
**ongoing** | **bool** | True while the site is still down. | 

## Example

```python
from flowhunt.models.am_i_cited_downtime_window import AmICitedDowntimeWindow

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedDowntimeWindow from a JSON string
am_i_cited_downtime_window_instance = AmICitedDowntimeWindow.from_json(json)
# print the JSON string representation of the object
print(AmICitedDowntimeWindow.to_json())

# convert the object into a dict
am_i_cited_downtime_window_dict = am_i_cited_downtime_window_instance.to_dict()
# create an instance of AmICitedDowntimeWindow from a dict
am_i_cited_downtime_window_from_dict = AmICitedDowntimeWindow.from_dict(am_i_cited_downtime_window_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


