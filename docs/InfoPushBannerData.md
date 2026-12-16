# InfoPushBannerData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**image_url** | **str** |  | 
**name** | **object** |  | [optional] 
**on_pressed** | [**InfoPushDataClickable**](InfoPushDataClickable.md) |  | [optional] 

## Example

```python
from vrchatapi.models.info_push_banner_data import InfoPushBannerData

# TODO update the JSON string below
json = "{}"
# create an instance of InfoPushBannerData from a JSON string
info_push_banner_data_instance = InfoPushBannerData.from_json(json)
# print the JSON string representation of the object
print(InfoPushBannerData.to_json())

# convert the object into a dict
info_push_banner_data_dict = info_push_banner_data_instance.to_dict()
# create an instance of InfoPushBannerData from a dict
info_push_banner_data_from_dict = InfoPushBannerData.from_dict(info_push_banner_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


