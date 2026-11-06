# SessionChartsRequest

Session charts scoped by the same filters as the history grid.  ``ChartsFeedbackRequest`` alone is date-only, so the metrics tiles and the chart on /aistudio/chatbot-history contradicted the filtered table beside them (issue #7498). Inheriting every ``FlowSessionViewSearchRequest`` filter keeps both surfaces on one scope; ``extra=\"forbid\"`` makes a filter this endpoint cannot honour a 422 instead of a silent drop — the very failure mode that hid the bug. Kept separate from ``ChartsFeedbackRequest`` rather than widening it, because /chart_tool_calls shares that model and does not apply these filters — widening it would spread the same accept-and-ignore defect to it. /chart_session_duration uses this model too.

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
**start_date** | **datetime** | The start date | [optional] 
**end_date** | **datetime** | The end date | [optional] 

## Example

```python
from flowhunt.models.session_charts_request import SessionChartsRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SessionChartsRequest from a JSON string
session_charts_request_instance = SessionChartsRequest.from_json(json)
# print the JSON string representation of the object
print(SessionChartsRequest.to_json())

# convert the object into a dict
session_charts_request_dict = session_charts_request_instance.to_dict()
# create an instance of SessionChartsRequest from a dict
session_charts_request_from_dict = SessionChartsRequest.from_dict(session_charts_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


