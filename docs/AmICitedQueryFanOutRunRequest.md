# AmICitedQueryFanOutRunRequest

Start a free ChatGPT Query Fan-Out for one seed query.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query** | **str** | Seed query to expand, e.g. &#39;best AI automation tools&#39;. | 

## Example

```python
from flowhunt.models.am_i_cited_query_fan_out_run_request import AmICitedQueryFanOutRunRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedQueryFanOutRunRequest from a JSON string
am_i_cited_query_fan_out_run_request_instance = AmICitedQueryFanOutRunRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedQueryFanOutRunRequest.to_json())

# convert the object into a dict
am_i_cited_query_fan_out_run_request_dict = am_i_cited_query_fan_out_run_request_instance.to_dict()
# create an instance of AmICitedQueryFanOutRunRequest from a dict
am_i_cited_query_fan_out_run_request_from_dict = AmICitedQueryFanOutRunRequest.from_dict(am_i_cited_query_fan_out_run_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


