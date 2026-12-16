# InfoPushContentShelfData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content_source** | [**InfoPushDataContentSource**](InfoPushDataContentSource.md) |  | 
**controls** | [**List[InfoPushDataControl]**](InfoPushDataControl.md) |  | 
**image_url** | **str** |  | 
**on_pressed** | [**InfoPushDataClickable**](InfoPushDataClickable.md) |  | 
**presentation** | [**InfoPushDataPresentation**](InfoPushDataPresentation.md) |  | 
**schema_version** | **int** |  | 
**subtitle** | **str** |  | 
**thumbnail_image_url** | **str** |  | 
**title** | **str** |  | 

## Example

```python
from vrchatapi.models.info_push_content_shelf_data import InfoPushContentShelfData

# TODO update the JSON string below
json = "{}"
# create an instance of InfoPushContentShelfData from a JSON string
info_push_content_shelf_data_instance = InfoPushContentShelfData.from_json(json)
# print the JSON string representation of the object
print(InfoPushContentShelfData.to_json())

# convert the object into a dict
info_push_content_shelf_data_dict = info_push_content_shelf_data_instance.to_dict()
# create an instance of InfoPushContentShelfData from a dict
info_push_content_shelf_data_from_dict = InfoPushContentShelfData.from_dict(info_push_content_shelf_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


