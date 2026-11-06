# AmICitedEshopCalendarResponse

Calendar patterns for one domain and window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**weekdays** | [**List[AmICitedEshopCalendarSlot]**](AmICitedEshopCalendarSlot.md) |  | 
**day_types** | [**List[AmICitedEshopCalendarSlot]**](AmICitedEshopCalendarSlot.md) | Slot 0 is weekdays, 1 weekend days and 2 public holidays. Each day counts once, a holiday is taken out of the weekday or weekend it fell on, and slot 2 is absent when no holiday fell in the window. | 
**holidays** | [**List[AmICitedEshopCalendarHoliday]**](AmICitedEshopCalendarHoliday.md) |  | 
**holidays_status** | **str** | not_configured: no market saved in Important events, so no day is a holiday. unavailable: the holiday feed could not be read, so holidays count as ordinary days. | 
**days_of_month** | [**List[AmICitedEshopCalendarSlot]**](AmICitedEshopCalendarSlot.md) |  | 
**months** | [**List[AmICitedEshopCalendarSlot]**](AmICitedEshopCalendarSlot.md) |  | 
**hours** | [**List[AmICitedEshopCalendarSlot]**](AmICitedEshopCalendarSlot.md) |  | 
**heatmap** | [**List[AmICitedEshopHeatmapCell]**](AmICitedEshopHeatmapCell.md) |  | 
**week_of_month** | [**List[AmICitedEshopTradingDaySlot]**](AmICitedEshopTradingDaySlot.md) |  | 
**payday_window** | [**List[AmICitedEshopTradingDaySlot]**](AmICitedEshopTradingDaySlot.md) |  | 
**currency_code** | **str** |  | 
**min_occurrences_for_average** | **int** | Below this a slot is one observation, not an average. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_calendar_response import AmICitedEshopCalendarResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopCalendarResponse from a JSON string
am_i_cited_eshop_calendar_response_instance = AmICitedEshopCalendarResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopCalendarResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_calendar_response_dict = am_i_cited_eshop_calendar_response_instance.to_dict()
# create an instance of AmICitedEshopCalendarResponse from a dict
am_i_cited_eshop_calendar_response_from_dict = AmICitedEshopCalendarResponse.from_dict(am_i_cited_eshop_calendar_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


