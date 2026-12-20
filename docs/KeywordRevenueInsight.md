# KeywordRevenueInsight


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start_date** | **date** |  | 
**end_date** | **date** |  | 
**report** | **str** |  | 
**model** | **str** |  | 
**currency** | **str** |  | [optional] 
**keywords** | [**List[KeywordRevenueItem]**](KeywordRevenueItem.md) |  | 
**keyword_count** | **int** |  | 
**attributed** | [**RevenueShare**](RevenueShare.md) |  | 
**hidden** | [**RevenueShare**](RevenueShare.md) |  | 
**unmatched** | [**RevenueShare**](RevenueShare.md) |  | 
**lag_buckets** | [**List[LagBucketItem]**](LagBucketItem.md) |  | 
**organic_clicks** | **int** |  | 
**revenue_per_click** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.keyword_revenue_insight import KeywordRevenueInsight

# TODO update the JSON string below
json = "{}"
# create an instance of KeywordRevenueInsight from a JSON string
keyword_revenue_insight_instance = KeywordRevenueInsight.from_json(json)
# print the JSON string representation of the object
print(KeywordRevenueInsight.to_json())

# convert the object into a dict
keyword_revenue_insight_dict = keyword_revenue_insight_instance.to_dict()
# create an instance of KeywordRevenueInsight from a dict
keyword_revenue_insight_from_dict = KeywordRevenueInsight.from_dict(keyword_revenue_insight_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


