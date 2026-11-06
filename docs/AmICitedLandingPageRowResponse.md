# AmICitedLandingPageRowResponse

One landing page's traffic and attributed outcome aggregate.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**landing_page_url** | **str** |  | 
**visits** | **int** |  | 
**engaged_visits** | **int** |  | 
**attributed_conversions** | **float** |  | 
**conversion_rate** | **float** |  | 
**attributed_value_micros** | **int** |  | 
**value_per_visit_micros** | **float** |  | 
**currency** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_landing_page_row_response import AmICitedLandingPageRowResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedLandingPageRowResponse from a JSON string
am_i_cited_landing_page_row_response_instance = AmICitedLandingPageRowResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedLandingPageRowResponse.to_json())

# convert the object into a dict
am_i_cited_landing_page_row_response_dict = am_i_cited_landing_page_row_response_instance.to_dict()
# create an instance of AmICitedLandingPageRowResponse from a dict
am_i_cited_landing_page_row_response_from_dict = AmICitedLandingPageRowResponse.from_dict(am_i_cited_landing_page_row_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


