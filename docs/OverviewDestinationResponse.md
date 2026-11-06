# OverviewDestinationResponse

Serialize typed navigation context for an attention flag.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | **str** |  | 
**domain_id** | **str** |  | 
**source_id** | **str** |  | [optional] 
**run_id** | **str** |  | [optional] 
**monitor_id** | **str** |  | [optional] 
**connection_id** | **str** |  | [optional] 
**start_date** | **date** |  | [optional] 
**end_date** | **date** |  | [optional] 

## Example

```python
from flowhunt.models.overview_destination_response import OverviewDestinationResponse

# TODO update the JSON string below
json = "{}"
# create an instance of OverviewDestinationResponse from a JSON string
overview_destination_response_instance = OverviewDestinationResponse.from_json(json)
# print the JSON string representation of the object
print(OverviewDestinationResponse.to_json())

# convert the object into a dict
overview_destination_response_dict = overview_destination_response_instance.to_dict()
# create an instance of OverviewDestinationResponse from a dict
overview_destination_response_from_dict = OverviewDestinationResponse.from_dict(overview_destination_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


