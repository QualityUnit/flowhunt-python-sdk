# AmICitedAcquisitionPageRowResponse

One entry URL's acquired cohort and what that cohort did afterwards.  The three money columns are never added together. `purchase_value_micros` is what purchases brought in, `event_value_micros` is the value other measured conversions carried, and `estimated_value_micros` is what the operator configured a conversion to be worth. A `40` lead estimate beside a `200` purchase is two figures, not `240`.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**landing_page_url** | **str** |  | 
**channel** | **str** |  | 
**source** | **str** |  | 
**medium** | **str** |  | 
**acquired_visitors** | **int** |  | 
**purchasers** | **int** |  | 
**purchases** | **int** |  | 
**purchase_value_micros** | **int** |  | 
**converting_visitors** | **int** |  | 
**conversions** | **int** |  | 
**event_value_micros** | **int** |  | 
**estimated_conversions** | **int** |  | 
**estimated_value_micros** | **int** |  | 
**purchaser_rate** | **float** |  | 
**revenue_per_acquired_visitor_micros** | **float** |  | 
**unpriced_value_currencies** | **List[str]** |  | 

## Example

```python
from flowhunt.models.am_i_cited_acquisition_page_row_response import AmICitedAcquisitionPageRowResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAcquisitionPageRowResponse from a JSON string
am_i_cited_acquisition_page_row_response_instance = AmICitedAcquisitionPageRowResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedAcquisitionPageRowResponse.to_json())

# convert the object into a dict
am_i_cited_acquisition_page_row_response_dict = am_i_cited_acquisition_page_row_response_instance.to_dict()
# create an instance of AmICitedAcquisitionPageRowResponse from a dict
am_i_cited_acquisition_page_row_response_from_dict = AmICitedAcquisitionPageRowResponse.from_dict(am_i_cited_acquisition_page_row_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


