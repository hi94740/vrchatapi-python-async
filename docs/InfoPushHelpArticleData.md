# InfoPushHelpArticleData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**article** | [**InfoPushDataArticle**](InfoPushDataArticle.md) |  | 
**description** | **object** |  | 
**image_url** | **str** |  | 
**name** | **object** |  | 

## Example

```python
from vrchatapi.models.info_push_help_article_data import InfoPushHelpArticleData

# TODO update the JSON string below
json = "{}"
# create an instance of InfoPushHelpArticleData from a JSON string
info_push_help_article_data_instance = InfoPushHelpArticleData.from_json(json)
# print the JSON string representation of the object
print(InfoPushHelpArticleData.to_json())

# convert the object into a dict
info_push_help_article_data_dict = info_push_help_article_data_instance.to_dict()
# create an instance of InfoPushHelpArticleData from a dict
info_push_help_article_data_from_dict = InfoPushHelpArticleData.from_dict(info_push_help_article_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


