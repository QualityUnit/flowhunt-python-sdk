# AmICitedEshopRepeatResponse

The repeat-purchase group, for one domain and window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**order_frequency** | [**List[AmICitedOrderFrequencyBucket]**](AmICitedOrderFrequencyBucket.md) |  | 
**gap_distribution** | [**List[AmICitedGapBucket]**](AmICitedGapBucket.md) |  | 
**transitions** | [**List[AmICitedTransitionTiming]**](AmICitedTransitionTiming.md) |  | 
**follow_up_orders** | **int** | Orders placed the same or the next calendar day after the customer&#39;s previous order. Left out of the gaps and transitions unless follow-ups were asked for, and the orders after them renumbered, so a customer&#39;s first real repeat is always their 1 -&gt; 2 transition. | 
**comparison_transitions** | [**List[AmICitedTransitionTiming]**](AmICitedTransitionTiming.md) | The same transitions over the comparison window. Empty when no comparison window was supplied. | 
**trailing_year_transitions** | [**List[AmICitedTransitionTiming]**](AmICitedTransitionTiming.md) | The same transitions over the 365 days ending on the window&#39;s last day, counting only gaps no longer than the window, since the window cannot see a longer one. Empty when the window spans a year or more, which already holds the trailing year. | 
**time_to_nth** | [**List[AmICitedTimeToNth]**](AmICitedTimeToNth.md) |  | 
**value_by_sequence** | [**List[AmICitedValueBySequence]**](AmICitedValueBySequence.md) |  | 
**order_size_mix** | [**List[AmICitedOrderSizeBucket]**](AmICitedOrderSizeBucket.md) |  | 
**concentration** | [**List[AmICitedConcentrationPoint]**](AmICitedConcentrationPoint.md) |  | 
**monthly_revenue_split** | [**List[AmICitedMonthlyRevenueSplit]**](AmICitedMonthlyRevenueSplit.md) |  | 
**weekly_returning_share** | [**List[AmICitedWeeklyReturningShare]**](AmICitedWeeklyReturningShare.md) |  | 
**currency_code** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_repeat_response import AmICitedEshopRepeatResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopRepeatResponse from a JSON string
am_i_cited_eshop_repeat_response_instance = AmICitedEshopRepeatResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopRepeatResponse.to_json())

# convert the object into a dict
am_i_cited_eshop_repeat_response_dict = am_i_cited_eshop_repeat_response_instance.to_dict()
# create an instance of AmICitedEshopRepeatResponse from a dict
am_i_cited_eshop_repeat_response_from_dict = AmICitedEshopRepeatResponse.from_dict(am_i_cited_eshop_repeat_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


