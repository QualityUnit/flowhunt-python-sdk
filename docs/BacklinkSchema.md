# BacklinkSchema

One monitored backlink and its latest observation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backlink_id** | **str** |  | 
**domain_id** | **str** |  | 
**source_url** | **str** |  | 
**destination_url** | **str** |  | 
**note** | **str** |  | [optional] 
**check_interval_seconds** | **int** |  | 
**source_metrics** | [**BacklinkSourceMetricsSummarySchema**](BacklinkSourceMetricsSummarySchema.md) |  | [optional] 
**source_metrics_state** | [**SourceMetricsState**](SourceMetricsState.md) |  | [optional] 
**source_domain_rank** | **int** |  | [optional] 
**render_with_browser** | **bool** |  | [optional] [default to False]
**last_check_method** | **str** | How the latest check read the page: http or browser | [optional] 
**enabled** | **bool** |  | 
**current_status** | **str** |  | 
**consecutive_failures** | **int** |  | 
**anchor_text** | **str** |  | [optional] 
**rel_attributes** | **List[str]** |  | [optional] 
**issues** | **List[str]** |  | [optional] 
**source_status_code** | **int** |  | [optional] 
**destination_status_code** | **int** |  | [optional] 
**destination_final_url** | **str** |  | [optional] 
**relevancy_score** | **float** |  | [optional] 
**last_error** | **str** |  | [optional] 
**link_created_at** | **str** |  | [optional] 
**partner_id** | **str** |  | [optional] 
**owner_user_id** | **str** |  | [optional] 
**cost_amount** | **float** |  | [optional] 
**cost_currency** | **str** |  | [optional] 
**first_seen_at** | **str** |  | [optional] 
**last_seen_at** | **str** |  | [optional] 
**lost_at** | **str** |  | [optional] 
**last_checked_at** | **str** |  | [optional] 
**last_status_change_at** | **str** |  | [optional] 
**next_check_at** | **str** |  | [optional] 
**created_at** | **str** |  | 
**updated_at** | **str** |  | 

## Example

```python
from flowhunt.models.backlink_schema import BacklinkSchema

# TODO update the JSON string below
json = "{}"
# create an instance of BacklinkSchema from a JSON string
backlink_schema_instance = BacklinkSchema.from_json(json)
# print the JSON string representation of the object
print(BacklinkSchema.to_json())

# convert the object into a dict
backlink_schema_dict = backlink_schema_instance.to_dict()
# create an instance of BacklinkSchema from a dict
backlink_schema_from_dict = BacklinkSchema.from_dict(backlink_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


