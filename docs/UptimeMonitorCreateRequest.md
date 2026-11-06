# UptimeMonitorCreateRequest

Payload for creating either a homepage or arbitrary-URL monitor.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** | Omit for the domain&#39;s homepage (zero-config on-ramp); otherwise the exact URL to monitor. | [optional] 
**check_interval_seconds** | **int** |  | [optional] 
**expected_status_codes** | **str** |  | [optional] [default to '2xx']
**keyword** | **str** |  | [optional] 
**keyword_must_be_absent** | **bool** |  | [optional] [default to False]
**degraded_threshold_ms** | **int** |  | [optional] [default to 3000]
**http_method** | **str** |  | [optional] [default to 'GET']
**request_headers** | **Dict[str, str]** |  | [optional] 
**request_body** | **str** |  | [optional] 
**alert_user_ids** | **List[str]** | Workspace-member user IDs to notify. Must be members of &#x60;&#x60;workspace_id&#x60;&#x60; — non-members return 400. Unactivated members are accepted but skipped at send time. | [optional] 
**alert_channels** | [**List[UptimeAlertChannelRequest]**](UptimeAlertChannelRequest.md) |  | [optional] 
**alert_on_degraded** | **bool** |  | [optional] [default to False]
**realert_interval_seconds** | **int** |  | [optional] 
**sla_target_pct** | [**SlaTargetPct**](SlaTargetPct.md) |  | [optional] 
**monitor_type** | **str** |  | [optional] [default to 'http']
**tcp_host** | **str** |  | [optional] 
**tcp_port** | **int** |  | [optional] 
**dns_hostname** | **str** |  | [optional] 
**dns_record_type** | **str** |  | [optional] 
**dns_expected_values** | **List[str]** |  | [optional] 
**transaction_steps** | [**List[UptimeTransactionStepRequest]**](UptimeTransactionStepRequest.md) |  | [optional] 

## Example

```python
from flowhunt.models.uptime_monitor_create_request import UptimeMonitorCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeMonitorCreateRequest from a JSON string
uptime_monitor_create_request_instance = UptimeMonitorCreateRequest.from_json(json)
# print the JSON string representation of the object
print(UptimeMonitorCreateRequest.to_json())

# convert the object into a dict
uptime_monitor_create_request_dict = uptime_monitor_create_request_instance.to_dict()
# create an instance of UptimeMonitorCreateRequest from a dict
uptime_monitor_create_request_from_dict = UptimeMonitorCreateRequest.from_dict(uptime_monitor_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


