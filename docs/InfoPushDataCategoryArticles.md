# InfoPushDataCategoryArticles


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ids** | **List[str]** |  | 
**name** | **object** |  | 
**ips_query** | [**InfoPushIpsQuery**](InfoPushIpsQuery.md) |  | 
**type** | **str** |  | 

## Example

```python
from vrchatapi.models.info_push_data_category_articles import InfoPushDataCategoryArticles

# TODO update the JSON string below
json = "{}"
# create an instance of InfoPushDataCategoryArticles from a JSON string
info_push_data_category_articles_instance = InfoPushDataCategoryArticles.from_json(json)
# print the JSON string representation of the object
print(InfoPushDataCategoryArticles.to_json())

# convert the object into a dict
info_push_data_category_articles_dict = info_push_data_category_articles_instance.to_dict()
# create an instance of InfoPushDataCategoryArticles from a dict
info_push_data_category_articles_from_dict = InfoPushDataCategoryArticles.from_dict(info_push_data_category_articles_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


