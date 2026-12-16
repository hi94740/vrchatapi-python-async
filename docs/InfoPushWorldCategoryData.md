# InfoPushWorldCategoryData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**icon_image_url** | **str** |  | 
**name** | **object** |  | 
**tooltip_description** | **object** |  | 
**content_list** | [**DynamicContentRow**](DynamicContentRow.md) |  | 
**hover_to_join** | **bool** |  | [optional] 
**short_name** | **object** |  | [optional] 
**thumbnail_image_url** | **str** |  | [optional] 

## Example

```python
from vrchatapi.models.info_push_world_category_data import InfoPushWorldCategoryData

# TODO update the JSON string below
json = "{}"
# create an instance of InfoPushWorldCategoryData from a JSON string
info_push_world_category_data_instance = InfoPushWorldCategoryData.from_json(json)
# print the JSON string representation of the object
print(InfoPushWorldCategoryData.to_json())

# convert the object into a dict
info_push_world_category_data_dict = info_push_world_category_data_instance.to_dict()
# create an instance of InfoPushWorldCategoryData from a dict
info_push_world_category_data_from_dict = InfoPushWorldCategoryData.from_dict(info_push_world_category_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


