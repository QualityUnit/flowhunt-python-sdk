# SiteAuditRunSchema

One quoted, scheduled, running or finished scan.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **str** |  | 
**domain_id** | **str** |  | 
**status** | **str** |  | 
**stop_reason** | **str** |  | [optional] 
**url_total** | **int** |  | 
**urls_planned** | **int** |  | 
**urls_fetched** | **int** |  | 
**urls_failed** | **int** |  | 
**links_found** | **int** |  | 
**quoted_micro_credits** | **int** |  | 
**charged_micro_credits** | **int** |  | 
**quoted_credits** | **float** |  | 
**charged_credits** | **float** |  | 
**current_rps** | **float** |  | [optional] 
**params** | [**SiteAuditParamsSchema**](SiteAuditParamsSchema.md) |  | 
**scan_date** | **date** |  | [optional] 
**parent_run_id** | **str** |  | [optional] 
**scheduled_for** | **str** |  | [optional] 
**quote_expires_at** | **str** |  | [optional] 
**confirmed_at** | **str** |  | [optional] 
**started_at** | **str** |  | [optional] 
**finished_at** | **str** |  | [optional] 
**last_progress_at** | **str** |  | [optional] 
**created_at** | **str** |  | 
**last_error** | **str** |  | [optional] 
**progress** | **float** |  | 
**pages_per_minute** | **float** |  | [optional] 
**estimated_finish_at** | **str** |  | [optional] 
**slowed_down** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.site_audit_run_schema import SiteAuditRunSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditRunSchema from a JSON string
site_audit_run_schema_instance = SiteAuditRunSchema.from_json(json)
# print the JSON string representation of the object
print(SiteAuditRunSchema.to_json())

# convert the object into a dict
site_audit_run_schema_dict = site_audit_run_schema_instance.to_dict()
# create an instance of SiteAuditRunSchema from a dict
site_audit_run_schema_from_dict = SiteAuditRunSchema.from_dict(site_audit_run_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


