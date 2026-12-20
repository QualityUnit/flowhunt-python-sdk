# BacklinkUpdateRequest

Payload for changing a backlink's mutable settings.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**note** | **str** |  | [optional] 
**check_interval_seconds** | **int** |  | [optional] 
**link_created_at** | **datetime** | When the link went live, if known | [optional] 
**render_with_browser** | **bool** | Whether to render the source page in a browser | [optional] 
**partner_id** | **str** | Link partner who supplied the link; send null to clear | [optional] 
**owner_user_id** | **str** | Teammate responsible for the link; send null to clear | [optional] 
**cost_amount** | **float** | What the link cost; 0 for free or exchanged, send null to clear | [optional] 
**cost_currency** | **str** | ISO 4217 code of the cost, required with cost_amount | [optional] 

## Example

```python
from flowhunt.models.backlink_update_request import BacklinkUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of BacklinkUpdateRequest from a JSON string
backlink_update_request_instance = BacklinkUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(BacklinkUpdateRequest.to_json())

# convert the object into a dict
backlink_update_request_dict = backlink_update_request_instance.to_dict()
# create an instance of BacklinkUpdateRequest from a dict
backlink_update_request_from_dict = BacklinkUpdateRequest.from_dict(backlink_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


