# SiteAuditVocabularyTermSchema

One word, as the internal links use it and as searchers type it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**term** | **str** |  | 
**links** | **int** |  | 
**link_targets** | **int** |  | 
**clicks** | **int** |  | 
**impressions** | **int** |  | 
**queries** | **int** |  | 
**conversions** | **float** |  | [optional] [default to 0.0]
**paid_clicks** | **int** |  | [optional] [default to 0]
**paid_impressions** | **int** |  | [optional] [default to 0]
**paid_conversions** | **float** |  | [optional] [default to 0.0]
**x** | **float** |  | [optional] 
**y** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.site_audit_vocabulary_term_schema import SiteAuditVocabularyTermSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SiteAuditVocabularyTermSchema from a JSON string
site_audit_vocabulary_term_schema_instance = SiteAuditVocabularyTermSchema.from_json(json)
# print the JSON string representation of the object
print(SiteAuditVocabularyTermSchema.to_json())

# convert the object into a dict
site_audit_vocabulary_term_schema_dict = site_audit_vocabulary_term_schema_instance.to_dict()
# create an instance of SiteAuditVocabularyTermSchema from a dict
site_audit_vocabulary_term_schema_from_dict = SiteAuditVocabularyTermSchema.from_dict(site_audit_vocabulary_term_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


