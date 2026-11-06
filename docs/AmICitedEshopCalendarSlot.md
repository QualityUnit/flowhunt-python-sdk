# AmICitedEshopCalendarSlot

One calendar slot, with the denominator its average was formed over.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**slot** | **int** |  | 
**occurrences** | **int** | How often the slot fell in the window — the divisor, shown. | 
**orders** | **int** |  | 
**units** | **float** |  | 
**revenue_net_micros** | **int** |  | 
**profit_micros** | **int** |  | 
**orders_per_occurrence** | **float** |  | 
**revenue_per_occurrence_micros** | **float** |  | 
**is_representative** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_calendar_slot import AmICitedEshopCalendarSlot

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopCalendarSlot from a JSON string
am_i_cited_eshop_calendar_slot_instance = AmICitedEshopCalendarSlot.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopCalendarSlot.to_json())

# convert the object into a dict
am_i_cited_eshop_calendar_slot_dict = am_i_cited_eshop_calendar_slot_instance.to_dict()
# create an instance of AmICitedEshopCalendarSlot from a dict
am_i_cited_eshop_calendar_slot_from_dict = AmICitedEshopCalendarSlot.from_dict(am_i_cited_eshop_calendar_slot_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


