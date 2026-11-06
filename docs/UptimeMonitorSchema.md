# UptimeMonitorSchema

One uptime monitor row shaped for the frontend list/detail views.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**monitor_id** | **str** |  | 
**domain_id** | **str** |  | 
**url** | **str** |  | 
**check_interval_seconds** | **int** |  | 
**enabled** | **bool** |  | 
**is_homepage** | **bool** |  | 
**expected_status_codes** | **str** |  | 
**keyword** | **str** |  | [optional] 
**keyword_must_be_absent** | **bool** |  | 
**degraded_threshold_ms** | **int** |  | 
**http_method** | **str** |  | [optional] [default to 'GET']
**request_headers** | **Dict[str, str]** |  | [optional] 
**request_body** | **str** |  | [optional] 
**alert_user_ids** | **List[str]** |  | [optional] [default to []]
**alert_channels** | [**List[UptimeAlertChannelSchema]**](UptimeAlertChannelSchema.md) |  | [optional] [default to []]
**alert_on_degraded** | **bool** |  | [optional] [default to False]
**realert_interval_seconds** | **int** |  | [optional] 
**monitor_type** | **str** |  | [optional] [default to 'http']
**tcp_host** | **str** |  | [optional] 
**tcp_port** | **int** |  | [optional] 
**dns_hostname** | **str** |  | [optional] 
**dns_record_type** | **str** |  | [optional] 
**dns_expected_values** | **List[str]** |  | [optional] [default to []]
**transaction_steps** | **List[Dict[str, object]]** |  | [optional] 
**current_status** | **str** |  | 
**consecutive_failures** | **int** |  | 
**current_incident_id** | **str** |  | [optional] 
**last_checked_at** | **datetime** |  | [optional] 
**next_check_at** | **datetime** |  | [optional] 
**sla_target_pct** | **str** |  | [optional] 
**badge_token** | **str** |  | [optional] 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 

## Example

```python
from flowhunt.models.uptime_monitor_schema import UptimeMonitorSchema

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeMonitorSchema from a JSON string
uptime_monitor_schema_instance = UptimeMonitorSchema.from_json(json)
# print the JSON string representation of the object
print(UptimeMonitorSchema.to_json())

# convert the object into a dict
uptime_monitor_schema_dict = uptime_monitor_schema_instance.to_dict()
# create an instance of UptimeMonitorSchema from a dict
uptime_monitor_schema_from_dict = UptimeMonitorSchema.from_dict(uptime_monitor_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


