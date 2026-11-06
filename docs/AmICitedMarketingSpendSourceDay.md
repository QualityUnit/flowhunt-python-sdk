# AmICitedMarketingSpendSourceDay

Daily reporting-currency spend for platforms, custom channels and costs.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **date** |  | 
**source_id** | **str** |  | 
**source_name** | **str** |  | 
**source_kind** | **str** |  | 
**spend_micros** | **int** |  | 
**impressions** | **int** |  | [optional] 
**clicks** | **int** |  | [optional] 
**reach** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_marketing_spend_source_day import AmICitedMarketingSpendSourceDay

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedMarketingSpendSourceDay from a JSON string
am_i_cited_marketing_spend_source_day_instance = AmICitedMarketingSpendSourceDay.from_json(json)
# print the JSON string representation of the object
print(AmICitedMarketingSpendSourceDay.to_json())

# convert the object into a dict
am_i_cited_marketing_spend_source_day_dict = am_i_cited_marketing_spend_source_day_instance.to_dict()
# create an instance of AmICitedMarketingSpendSourceDay from a dict
am_i_cited_marketing_spend_source_day_from_dict = AmICitedMarketingSpendSourceDay.from_dict(am_i_cited_marketing_spend_source_day_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


