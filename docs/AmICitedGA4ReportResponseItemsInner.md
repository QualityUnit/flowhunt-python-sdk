# AmICitedGA4ReportResponseItemsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **date** |  | 
**channel** | **str** |  | 
**visits** | **int** |  | 
**attributed_conversions** | **float** |  | 
**attributed_value_micros** | **int** |  | 
**currency** | **str** |  | 
**unattributed_conversions** | **float** |  | 
**first_time_conversions** | **float** |  | 
**returning_conversions** | **float** |  | 
**country** | **str** |  | 
**region** | **str** |  | 
**city** | **str** |  | 
**platform** | **str** |  | 
**campaign_id** | **str** |  | 
**campaign_name** | **str** |  | 
**cost_micros** | **int** |  | 
**cost_currency** | **str** |  | 
**value_currency** | **str** |  | 
**cac_micros** | **float** |  | 
**cpa_micros** | **float** |  | 
**roas** | **float** |  | 
**match_state** | **str** |  | 
**currency_diagnostic** | **str** |  | 
**unpriced_value_currencies** | **List[str]** |  | 
**landing_page_url** | **str** |  | 
**engaged_visits** | **int** |  | 
**conversion_rate** | **float** |  | 
**value_per_visit_micros** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_ga4_report_response_items_inner import AmICitedGA4ReportResponseItemsInner

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedGA4ReportResponseItemsInner from a JSON string
am_i_cited_ga4_report_response_items_inner_instance = AmICitedGA4ReportResponseItemsInner.from_json(json)
# print the JSON string representation of the object
print(AmICitedGA4ReportResponseItemsInner.to_json())

# convert the object into a dict
am_i_cited_ga4_report_response_items_inner_dict = am_i_cited_ga4_report_response_items_inner_instance.to_dict()
# create an instance of AmICitedGA4ReportResponseItemsInner from a dict
am_i_cited_ga4_report_response_items_inner_from_dict = AmICitedGA4ReportResponseItemsInner.from_dict(am_i_cited_ga4_report_response_items_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


