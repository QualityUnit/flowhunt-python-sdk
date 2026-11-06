# UptimeMonitorUpdateRequest

Payload for updating a monitor's mutable configuration.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**check_interval_seconds** | **int** |  | [optional] 
**expected_status_codes** | **str** |  | [optional] 
**keyword** | **str** |  | [optional] 
**keyword_must_be_absent** | **bool** |  | [optional] 
**degraded_threshold_ms** | **int** |  | [optional] 
**http_method** | **str** |  | [optional] 
**request_headers** | **Dict[str, str]** |  | [optional] 
**request_body** | **str** |  | [optional] 
**alert_user_ids** | **List[str]** | Workspace-member user IDs to notify. Must be members of &#x60;&#x60;workspace_id&#x60;&#x60; — non-members return 400. | [optional] 
**alert_channels** | [**List[UptimeAlertChannelRequest]**](UptimeAlertChannelRequest.md) |  | [optional] 
**alert_on_degraded** | **bool** |  | [optional] 
**realert_interval_seconds** | **int** |  | [optional] 
**sla_target_pct** | [**SlaTargetPct**](SlaTargetPct.md) |  | [optional] 
**monitor_type** | **str** |  | [optional] 
**tcp_host** | **str** |  | [optional] 
**tcp_port** | **int** |  | [optional] 
**dns_hostname** | **str** |  | [optional] 
**dns_record_type** | **str** |  | [optional] 
**dns_expected_values** | **List[str]** |  | [optional] 
**transaction_steps** | [**List[UptimeTransactionStepRequest]**](UptimeTransactionStepRequest.md) |  | [optional] 

## Example

```python
from flowhunt.models.uptime_monitor_update_request import UptimeMonitorUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeMonitorUpdateRequest from a JSON string
uptime_monitor_update_request_instance = UptimeMonitorUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(UptimeMonitorUpdateRequest.to_json())

# convert the object into a dict
uptime_monitor_update_request_dict = uptime_monitor_update_request_instance.to_dict()
# create an instance of UptimeMonitorUpdateRequest from a dict
uptime_monitor_update_request_from_dict = UptimeMonitorUpdateRequest.from_dict(uptime_monitor_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


