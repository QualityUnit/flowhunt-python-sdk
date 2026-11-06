# FlowHuntAccountsAudienceRequest

A workspace's report recipients, or picked FlowHunt accounts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source** | **str** |  | 
**target_workspace_id** | **str** |  | [optional] 
**target_user_ids** | **List[str]** |  | [optional] [default to []]

## Example

```python
from flowhunt.models.flow_hunt_accounts_audience_request import FlowHuntAccountsAudienceRequest

# TODO update the JSON string below
json = "{}"
# create an instance of FlowHuntAccountsAudienceRequest from a JSON string
flow_hunt_accounts_audience_request_instance = FlowHuntAccountsAudienceRequest.from_json(json)
# print the JSON string representation of the object
print(FlowHuntAccountsAudienceRequest.to_json())

# convert the object into a dict
flow_hunt_accounts_audience_request_dict = flow_hunt_accounts_audience_request_instance.to_dict()
# create an instance of FlowHuntAccountsAudienceRequest from a dict
flow_hunt_accounts_audience_request_from_dict = FlowHuntAccountsAudienceRequest.from_dict(flow_hunt_accounts_audience_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


