# FlowSessionViewExportRequest

Search-scoped CSV export of chatbot session views.  Inherits every filter on ``FlowSessionViewSearchRequest`` so the export uses the exact same scope the caller currently sees in the History > Chatbots history grid. ``columns`` picks which columns land in the CSV; ``limit`` / ``pagination`` from the parent are ignored — the service enforces its own cap.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**chatbot_id** | **str** | Chatbot ID | [optional] 
**flow_id** | **str** | Agent ID | [optional] 
**tags** | **List[str]** | Tags to filter by | [optional] 
**limit** | **int** | Limit | [optional] [default to 100]
**created_at_filter** | **Dict[str, object]** | Range on the session&#39;s creation time. Combine &#39;gte&#39; (from, inclusive) with &#39;lte&#39; (to, inclusive) for a time window, or send either one alone. Use ISO 8601 datetimes with a timezone offset. | [optional] 
**last_message_at_filter** | **Dict[str, object]** | Filter for last message at | [optional] 
**duration_filter** | **Dict[str, object]** | Filter for duration | [optional] 
**msg_count_filter** | **int** | Minimum customer (HUMAN) message count per session (must be &gt; 0). Defaults to 1 so only sessions with no customer reply are hidden. | [optional] [default to 1]
**credits_filter** | **Dict[str, object]** | Filter for credits | [optional] 
**chatbot_name** | **str** | Chatbot name to match | [optional] 
**flow_name** | **str** | Agent name to match | [optional] 
**ipaddress_filter** | **Dict[str, object]** | Filter for IP address | [optional] 
**pagination** | [**Pagination**](Pagination.md) | Cursor for the next page; &#39;limit&#39; is the page size. Omit it for the first page. For the next page send the last returned session&#39;s &#39;created_at&#39; as &#39;sorting_key_value&#39; and its &#39;chatbot_id&#39; as &#39;scroll_id&#39; (&#39;flow_id&#39; when &#39;flow_id&#39; is set). | [optional] 
**stable_session_cursor** | **bool** | Use session_id as the unique cursor tie-breaker. When enabled, pagination.scroll_id must be the last returned session_id. | [optional] [default to False]
**positive_feedback** | **int** | Positive feedback count | [optional] 
**negative_feedback** | **int** | Negative feedback count | [optional] 
**error_message** | **int** | Error message count | [optional] 
**status_filter** | **str** | Filter by derived status: &#39;running&#39;, &#39;completed&#39;, or &#39;failed&#39; | [optional] 
**escalated_filter** | **bool** | Filter by human handoff: true keeps only sessions a human_assist step escalated, false only those it did not. Omit for both. | [optional] 
**exclude_tags** | **List[str]** | Sessions carrying any of these tags are left out | [optional] 
**columns** | [**List[FlowSessionExportColumn]**](FlowSessionExportColumn.md) | Columns to include in the CSV, in the order the caller wants them. Defaults to every column. | [optional] 

## Example

```python
from flowhunt.models.flow_session_view_export_request import FlowSessionViewExportRequest

# TODO update the JSON string below
json = "{}"
# create an instance of FlowSessionViewExportRequest from a JSON string
flow_session_view_export_request_instance = FlowSessionViewExportRequest.from_json(json)
# print the JSON string representation of the object
print(FlowSessionViewExportRequest.to_json())

# convert the object into a dict
flow_session_view_export_request_dict = flow_session_view_export_request_instance.to_dict()
# create an instance of FlowSessionViewExportRequest from a dict
flow_session_view_export_request_from_dict = FlowSessionViewExportRequest.from_dict(flow_session_view_export_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


