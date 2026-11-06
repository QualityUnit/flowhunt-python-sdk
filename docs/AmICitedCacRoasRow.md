# AmICitedCacRoasRow

One campaign-day row.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **date** |  | 
**platform** | **str** |  | 
**campaign_id** | **str** |  | 
**campaign_name** | **str** |  | 
**channel** | **str** |  | 
**model** | **str** |  | 
**lookback_days** | **int** |  | 
**cost_micros** | **int** |  | 
**cost_currency** | **str** |  | 
**attributed_conversions** | **float** |  | 
**attributed_value_micros** | **int** |  | 
**value_currency** | **str** |  | 
**cac_micros** | **float** |  | 
**cpa_micros** | **float** |  | 
**roas** | **float** |  | 
**match_state** | **str** |  | 
**currency_diagnostic** | **str** |  | 
**unpriced_value_currency** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_cac_roas_row import AmICitedCacRoasRow

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedCacRoasRow from a JSON string
am_i_cited_cac_roas_row_instance = AmICitedCacRoasRow.from_json(json)
# print the JSON string representation of the object
print(AmICitedCacRoasRow.to_json())

# convert the object into a dict
am_i_cited_cac_roas_row_dict = am_i_cited_cac_roas_row_instance.to_dict()
# create an instance of AmICitedCacRoasRow from a dict
am_i_cited_cac_roas_row_from_dict = AmICitedCacRoasRow.from_dict(am_i_cited_cac_roas_row_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


