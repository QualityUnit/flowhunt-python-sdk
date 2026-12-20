# AmICitedLocalResultsSubmitResponse

Per-result outcomes of one upload.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**accepted** | **int** | Results stored or already stored. | 
**rejected** | **int** | Results that were not stored. | 
**results** | [**List[AmICitedLocalResultOutcomeItem]**](AmICitedLocalResultOutcomeItem.md) | One outcome per submitted result, in request order. | 

## Example

```python
from flowhunt.models.am_i_cited_local_results_submit_response import AmICitedLocalResultsSubmitResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedLocalResultsSubmitResponse from a JSON string
am_i_cited_local_results_submit_response_instance = AmICitedLocalResultsSubmitResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedLocalResultsSubmitResponse.to_json())

# convert the object into a dict
am_i_cited_local_results_submit_response_dict = am_i_cited_local_results_submit_response_instance.to_dict()
# create an instance of AmICitedLocalResultsSubmitResponse from a dict
am_i_cited_local_results_submit_response_from_dict = AmICitedLocalResultsSubmitResponse.from_dict(am_i_cited_local_results_submit_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


