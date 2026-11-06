# AmICitedGA4AcquisitionQueriesResponse

Allocated organic query value with the coverage it was divided by.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**connected** | **bool** |  | 
**has_data** | **bool** |  | 
**reporting_currency_code** | **str** |  | 
**outcome_window_days** | **int** |  | 
**coverage** | **float** |  | 
**health** | [**AmICitedReportHealthResponse**](AmICitedReportHealthResponse.md) |  | 
**items** | [**List[AmICitedAcquisitionQueryRowResponse]**](AmICitedAcquisitionQueryRowResponse.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_ga4_acquisition_queries_response import AmICitedGA4AcquisitionQueriesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedGA4AcquisitionQueriesResponse from a JSON string
am_i_cited_ga4_acquisition_queries_response_instance = AmICitedGA4AcquisitionQueriesResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedGA4AcquisitionQueriesResponse.to_json())

# convert the object into a dict
am_i_cited_ga4_acquisition_queries_response_dict = am_i_cited_ga4_acquisition_queries_response_instance.to_dict()
# create an instance of AmICitedGA4AcquisitionQueriesResponse from a dict
am_i_cited_ga4_acquisition_queries_response_from_dict = AmICitedGA4AcquisitionQueriesResponse.from_dict(am_i_cited_ga4_acquisition_queries_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


