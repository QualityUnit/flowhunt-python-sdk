# LinkedInMoversRowResponse

Compare one campaign group's current and previous delivery.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**campaign_id** | **str** |  | 
**campaign_name** | **str** |  | 
**current** | [**LinkedInMoversMetricsResponse**](LinkedInMoversMetricsResponse.md) |  | 
**previous** | [**LinkedInMoversMetricsResponse**](LinkedInMoversMetricsResponse.md) |  | 
**changes** | [**Dict[str, LinkedInMetricChangeResponse]**](LinkedInMetricChangeResponse.md) |  | 
**status** | **str** |  | 

## Example

```python
from flowhunt.models.linked_in_movers_row_response import LinkedInMoversRowResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInMoversRowResponse from a JSON string
linked_in_movers_row_response_instance = LinkedInMoversRowResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInMoversRowResponse.to_json())

# convert the object into a dict
linked_in_movers_row_response_dict = linked_in_movers_row_response_instance.to_dict()
# create an instance of LinkedInMoversRowResponse from a dict
linked_in_movers_row_response_from_dict = LinkedInMoversRowResponse.from_dict(linked_in_movers_row_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


