# BacklinkCreateRequest

Payload for registering one backlink to monitor.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_url** | **str** |  | 
**destination_url** | **str** |  | 
**note** | **str** |  | [optional] 
**check_interval_seconds** | **int** |  | [optional] 
**link_created_at** | **datetime** | When the link went live, if known | [optional] 
**render_with_browser** | **bool** | Fetch the source page in a real browser so links added by JavaScript are seen. Costs more credits per check. | [optional] [default to False]
**partner_id** | **str** | Link partner who supplied the link | [optional] 
**owner_user_id** | **str** | Teammate responsible for the link | [optional] 
**cost_amount** | **float** | What the link cost; 0 for free or exchanged, omit if unknown | [optional] 
**cost_currency** | **str** | ISO 4217 code of the cost, required with cost_amount | [optional] 

## Example

```python
from flowhunt.models.backlink_create_request import BacklinkCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of BacklinkCreateRequest from a JSON string
backlink_create_request_instance = BacklinkCreateRequest.from_json(json)
# print the JSON string representation of the object
print(BacklinkCreateRequest.to_json())

# convert the object into a dict
backlink_create_request_dict = backlink_create_request_instance.to_dict()
# create an instance of BacklinkCreateRequest from a dict
backlink_create_request_from_dict = BacklinkCreateRequest.from_dict(backlink_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


