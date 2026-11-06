# FlowSessionExportColumn

Columns selectable in the chatbot history CSV export.  Values are the exact CSV header strings emitted for each column and mirror the field names on ``FlowSessionViewResponse`` — except ``chat_history_link``, which is computed from ``workspace_id`` + ``session_id`` at export time rather than existing on the response.

## Enum

* `SESSION_ID` (value: `'session_id'`)

* `CHAT_SESSION_TITLE` (value: `'chat_session_title'`)

* `FLOW_ID` (value: `'flow_id'`)

* `FLOW_NAME` (value: `'flow_name'`)

* `CHATBOT_ID` (value: `'chatbot_id'`)

* `CHATBOT_NAME` (value: `'chatbot_name'`)

* `CREATED_AT` (value: `'created_at'`)

* `LAST_MSG_AT` (value: `'last_msg_at'`)

* `DURATION` (value: `'duration'`)

* `MSG_COUNT` (value: `'msg_count'`)

* `ERROR_MESSAGE_COUNT` (value: `'error_message_count'`)

* `POSITIVE_FEEDBACK_COUNT` (value: `'positive_feedback_count'`)

* `NEGATIVE_FEEDBACK_COUNT` (value: `'negative_feedback_count'`)

* `CREDITS` (value: `'credits'`)

* `TAGS` (value: `'tags'`)

* `URL` (value: `'url'`)

* `IPADDRESS` (value: `'ipaddress'`)

* `INITIAL_INPUT_MESSAGE` (value: `'initial_input_message'`)

* `EXECUTED_ON` (value: `'executed_on'`)

* `RUNNER_NAME` (value: `'runner_name'`)

* `VARIABLES` (value: `'variables'`)

* `CHAT_HISTORY_LINK` (value: `'chat_history_link'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


