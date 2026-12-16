# InfoPushMarketplacePageData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**icon_image_url** | **str** |  | 
**name** | **object** |  | 
**tooltip_description** | **object** |  | 
**categories** | [**List[InfoPushDataCategory]**](InfoPushDataCategory.md) |  | 
**featured_avatar_category_id** | **str** |  | [optional] 

## Example

```python
from vrchatapi.models.info_push_marketplace_page_data import InfoPushMarketplacePageData

# TODO update the JSON string below
json = "{}"
# create an instance of InfoPushMarketplacePageData from a JSON string
info_push_marketplace_page_data_instance = InfoPushMarketplacePageData.from_json(json)
# print the JSON string representation of the object
print(InfoPushMarketplacePageData.to_json())

# convert the object into a dict
info_push_marketplace_page_data_dict = info_push_marketplace_page_data_instance.to_dict()
# create an instance of InfoPushMarketplacePageData from a dict
info_push_marketplace_page_data_from_dict = InfoPushMarketplacePageData.from_dict(info_push_marketplace_page_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


