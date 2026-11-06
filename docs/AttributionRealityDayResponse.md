# AttributionRealityDayResponse

Compare one day's Meta conversion claims with realized shop outcomes.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **date** |  | 
**meta_observed** | **bool** |  | 
**meta_spend_micros** | **int** |  | 
**meta_conversions** | **float** |  | 
**meta_conversion_value_micros** | **int** |  | 
**realized_orders** | **int** |  | 
**realized_net_revenue_micros** | **int** |  | 
**conversion_divergence_ratio** | **float** |  | 
**realized_orders_unavailable_reason** | **str** |  | 

## Example

```python
from flowhunt.models.attribution_reality_day_response import AttributionRealityDayResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AttributionRealityDayResponse from a JSON string
attribution_reality_day_response_instance = AttributionRealityDayResponse.from_json(json)
# print the JSON string representation of the object
print(AttributionRealityDayResponse.to_json())

# convert the object into a dict
attribution_reality_day_response_dict = attribution_reality_day_response_instance.to_dict()
# create an instance of AttributionRealityDayResponse from a dict
attribution_reality_day_response_from_dict = AttributionRealityDayResponse.from_dict(attribution_reality_day_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


