# AmICitedGA4AcquisitionRevenueResponse

Entry-URL acquisition revenue with its coverage and maturity bounds.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**connected** | **bool** |  | 
**has_data** | **bool** |  | 
**reporting_currency_code** | **str** |  | 
**outcome_window_days** | **int** |  | 
**history_start** | **date** |  | 
**complete_through** | **date** |  | 
**health** | [**AmICitedReportHealthResponse**](AmICitedReportHealthResponse.md) |  | 
**items** | [**List[AmICitedAcquisitionPageRowResponse]**](AmICitedAcquisitionPageRowResponse.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_ga4_acquisition_revenue_response import AmICitedGA4AcquisitionRevenueResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedGA4AcquisitionRevenueResponse from a JSON string
am_i_cited_ga4_acquisition_revenue_response_instance = AmICitedGA4AcquisitionRevenueResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedGA4AcquisitionRevenueResponse.to_json())

# convert the object into a dict
am_i_cited_ga4_acquisition_revenue_response_dict = am_i_cited_ga4_acquisition_revenue_response_instance.to_dict()
# create an instance of AmICitedGA4AcquisitionRevenueResponse from a dict
am_i_cited_ga4_acquisition_revenue_response_from_dict = AmICitedGA4AcquisitionRevenueResponse.from_dict(am_i_cited_ga4_acquisition_revenue_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


