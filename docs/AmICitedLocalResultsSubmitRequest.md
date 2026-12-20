# AmICitedLocalResultsSubmitRequest

One batch of AI answers checked in the user's own browser.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **str** | The tracked domain every result in this batch belongs to. | 
**collector** | [**LocalResultCollector**](LocalResultCollector.md) | What collected the answers. Only &#x60;desktop&#x60; is accepted. | [optional] 
**results** | [**List[LocalResultItem]**](LocalResultItem.md) | The checked answers, at most 100 per call. One result is kept per prompt, engine, country and UTC day; sending the same day again updates it. | 

## Example

```python
from flowhunt.models.am_i_cited_local_results_submit_request import AmICitedLocalResultsSubmitRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedLocalResultsSubmitRequest from a JSON string
am_i_cited_local_results_submit_request_instance = AmICitedLocalResultsSubmitRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedLocalResultsSubmitRequest.to_json())

# convert the object into a dict
am_i_cited_local_results_submit_request_dict = am_i_cited_local_results_submit_request_instance.to_dict()
# create an instance of AmICitedLocalResultsSubmitRequest from a dict
am_i_cited_local_results_submit_request_from_dict = AmICitedLocalResultsSubmitRequest.from_dict(am_i_cited_local_results_submit_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


