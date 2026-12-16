# InfoPushLoadingScreenBannerData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**category** | **str** |  | 
**image_url** | **str** |  | 
**name** | **object** |  | 
**weight** | **int** |  | 

## Example

```python
from vrchatapi.models.info_push_loading_screen_banner_data import InfoPushLoadingScreenBannerData

# TODO update the JSON string below
json = "{}"
# create an instance of InfoPushLoadingScreenBannerData from a JSON string
info_push_loading_screen_banner_data_instance = InfoPushLoadingScreenBannerData.from_json(json)
# print the JSON string representation of the object
print(InfoPushLoadingScreenBannerData.to_json())

# convert the object into a dict
info_push_loading_screen_banner_data_dict = info_push_loading_screen_banner_data_instance.to_dict()
# create an instance of InfoPushLoadingScreenBannerData from a dict
info_push_loading_screen_banner_data_from_dict = InfoPushLoadingScreenBannerData.from_dict(info_push_loading_screen_banner_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


