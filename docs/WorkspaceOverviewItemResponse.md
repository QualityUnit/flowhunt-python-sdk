# WorkspaceOverviewItemResponse

Serialize every overview component for one owned domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **str** |  | 
**domain** | **str** |  | 
**brand** | **str** |  | [optional] 
**homepage_url** | **str** |  | 
**setup_status** | **str** |  | 
**credit_blocked_at** | **datetime** |  | [optional] 
**organic** | [**OrganicOverviewResponse**](OrganicOverviewResponse.md) |  | 
**audit** | [**AuditOverviewResponse**](AuditOverviewResponse.md) |  | 
**uptime** | [**UptimeOverviewResponse**](UptimeOverviewResponse.md) |  | 
**sources** | [**List[SourceOverviewResponse]**](SourceOverviewResponse.md) |  | [optional] 
**flags** | [**List[OverviewFlagResponse]**](OverviewFlagResponse.md) |  | [optional] 
**ai_share_of_voice** | [**AiShareOfVoiceOverviewResponse**](AiShareOfVoiceOverviewResponse.md) |  | 
**audit_error_pages** | [**AuditErrorPagesOverviewResponse**](AuditErrorPagesOverviewResponse.md) |  | 
**referring_domains** | [**ReferringDomainsOverviewResponse**](ReferringDomainsOverviewResponse.md) |  | 
**core_web_vitals** | [**CoreWebVitalsOverviewResponse**](CoreWebVitalsOverviewResponse.md) |  | 
**eshop_revenue** | [**EshopRevenueOverviewResponse**](EshopRevenueOverviewResponse.md) |  | 
**losing_pages** | [**LosingPagesOverviewResponse**](LosingPagesOverviewResponse.md) |  | 
**tags** | **List[str]** |  | [optional] 

## Example

```python
from flowhunt.models.workspace_overview_item_response import WorkspaceOverviewItemResponse

# TODO update the JSON string below
json = "{}"
# create an instance of WorkspaceOverviewItemResponse from a JSON string
workspace_overview_item_response_instance = WorkspaceOverviewItemResponse.from_json(json)
# print the JSON string representation of the object
print(WorkspaceOverviewItemResponse.to_json())

# convert the object into a dict
workspace_overview_item_response_dict = workspace_overview_item_response_instance.to_dict()
# create an instance of WorkspaceOverviewItemResponse from a dict
workspace_overview_item_response_from_dict = WorkspaceOverviewItemResponse.from_dict(workspace_overview_item_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


