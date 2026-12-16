# InfoPushAvatarCategoryData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content_list** | [**DynamicContentRow**](DynamicContentRow.md) |  | 
**image_url** | **str** |  | 

## Example

```python
from vrchatapi.models.info_push_avatar_category_data import InfoPushAvatarCategoryData

# TODO update the JSON string below
json = "{}"
# create an instance of InfoPushAvatarCategoryData from a JSON string
info_push_avatar_category_data_instance = InfoPushAvatarCategoryData.from_json(json)
# print the JSON string representation of the object
print(InfoPushAvatarCategoryData.to_json())

# convert the object into a dict
info_push_avatar_category_data_dict = info_push_avatar_category_data_instance.to_dict()
# create an instance of InfoPushAvatarCategoryData from a dict
info_push_avatar_category_data_from_dict = InfoPushAvatarCategoryData.from_dict(info_push_avatar_category_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


