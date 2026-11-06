# SiteAuditVocabularyResponse

How the words a site links with compare with the words it is found by.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **str** |  | 
**scan_date** | **date** |  | 
**traffic_since** | **date** |  | 
**traffic_until** | **date** |  | 
**source** | **str** |  | 
**covered_clicks** | **int** |  | 
**total_clicks** | **int** |  | 
**coverage** | **float** |  | [optional] 
**covered_conversions** | **float** |  | [optional] [default to 0.0]
**total_conversions** | **float** |  | [optional] [default to 0.0]
**conversion_coverage** | **float** |  | [optional] 
**covered_paid_clicks** | **int** |  | [optional] [default to 0]
**total_paid_clicks** | **int** |  | [optional] [default to 0]
**paid_coverage** | **float** |  | [optional] 
**covered_keyword_clicks** | **int** |  | [optional] [default to 0]
**total_keyword_clicks** | **int** |  | [optional] [default to 0]
**keyword_coverage** | **float** |  | [optional] 
**terms** | [**List[SiteAuditVocabularyTermSchema]**](SiteAuditVocabularyTermSchema.md) |  | 

## Example

```python
from flowhunt.models.site_audit_vocabulary_response import SiteAuditVocabularyResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditVocabularyResponse from a JSON string
site_audit_vocabulary_response_instance = SiteAuditVocabularyResponse.from_json(json)
# print the JSON string representation of the object
print(SiteAuditVocabularyResponse.to_json())

# convert the object into a dict
site_audit_vocabulary_response_dict = site_audit_vocabulary_response_instance.to_dict()
# create an instance of SiteAuditVocabularyResponse from a dict
site_audit_vocabulary_response_from_dict = SiteAuditVocabularyResponse.from_dict(site_audit_vocabulary_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


