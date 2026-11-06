# LinkedInMetricChangeResponse

Carry absolute and relative movement for one numeric metric.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**absolute** | **float** |  | 
**relative** | **float** |  | 

## Example

```python
from flowhunt.models.linked_in_metric_change_response import LinkedInMetricChangeResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInMetricChangeResponse from a JSON string
linked_in_metric_change_response_instance = LinkedInMetricChangeResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInMetricChangeResponse.to_json())

# convert the object into a dict
linked_in_metric_change_response_dict = linked_in_metric_change_response_instance.to_dict()
# create an instance of LinkedInMetricChangeResponse from a dict
linked_in_metric_change_response_from_dict = LinkedInMetricChangeResponse.from_dict(linked_in_metric_change_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


