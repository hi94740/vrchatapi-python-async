# WebsocketModifiedImageUpdate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**file_id** | **str** |  | 
**needs_processing** | **bool** |  | 
**pixel_size** | **float** |  | 
**version_number** | **float** |  | 

## Example

```python
from vrchatapi.models.websocket_modified_image_update import WebsocketModifiedImageUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of WebsocketModifiedImageUpdate from a JSON string
websocket_modified_image_update_instance = WebsocketModifiedImageUpdate.from_json(json)
# print the JSON string representation of the object
print(WebsocketModifiedImageUpdate.to_json())

# convert the object into a dict
websocket_modified_image_update_dict = websocket_modified_image_update_instance.to_dict()
# create an instance of WebsocketModifiedImageUpdate from a dict
websocket_modified_image_update_from_dict = WebsocketModifiedImageUpdate.from_dict(websocket_modified_image_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


