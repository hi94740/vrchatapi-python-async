# InfoPushTileData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**icon_image_url** | **str** |  | 
**name** | **object** |  | 
**tooltip_description** | **object** |  | 

## Example

```python
from vrchatapi.models.info_push_tile_data import InfoPushTileData

# TODO update the JSON string below
json = "{}"
# create an instance of InfoPushTileData from a JSON string
info_push_tile_data_instance = InfoPushTileData.from_json(json)
# print the JSON string representation of the object
print(InfoPushTileData.to_json())

# convert the object into a dict
info_push_tile_data_dict = info_push_tile_data_instance.to_dict()
# create an instance of InfoPushTileData from a dict
info_push_tile_data_from_dict = InfoPushTileData.from_dict(info_push_tile_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


