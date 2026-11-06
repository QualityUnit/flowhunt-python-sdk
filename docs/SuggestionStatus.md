# SuggestionStatus

Lifecycle of a prompt suggestion started from chat history.  ``PENDING`` — the suggester flow was started and is still running; poll ``improve_prompt/status`` with ``job_id``. ``SUCCESS`` — a usable rewrite is in ``suggested_prompt``. ``FAILED`` — the run finished but produced no usable rewrite (unparsable, a lossy summary, or a flow error); the current prompt is preserved. Absent when the response is only offering agent ``candidates``.

## Enum

* `PENDING` (value: `'PENDING'`)

* `SUCCESS` (value: `'SUCCESS'`)

* `FAILED` (value: `'FAILED'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


