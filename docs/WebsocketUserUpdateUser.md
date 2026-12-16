# WebsocketUserUpdateUser


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bio** | **str** |  | 
**current_avatar** | **str** |  | 
**current_avatar_image_url** | **str** |  | 
**current_avatar_thumbnail_image_url** | **str** |  | 
**display_name** | **str** |  | 
**fallback_avatar** | **str** |  | 
**id** | **str** | A users unique ID, usually in the form of &#x60;usr_c1644b5b-3ca4-45b4-97c6-a2a0de70d469&#x60;. Legacy players can have old IDs in the form of &#x60;8JoV9XEdpo&#x60;. The ID can never be changed. | 
**profile_pic_override** | **str** |  | 
**status** | [**UserStatus**](UserStatus.md) |  | [default to UserStatus.OFFLINE]
**status_description** | **str** |  | 
**tags** | **List[str]** |  | 
**user_icon** | **str** |  | 
**username** | **str** |  | 

## Example

```python
from vrchatapi.models.websocket_user_update_user import WebsocketUserUpdateUser

# TODO update the JSON string below
json = "{}"
# create an instance of WebsocketUserUpdateUser from a JSON string
websocket_user_update_user_instance = WebsocketUserUpdateUser.from_json(json)
# print the JSON string representation of the object
print(WebsocketUserUpdateUser.to_json())

# convert the object into a dict
websocket_user_update_user_dict = websocket_user_update_user_instance.to_dict()
# create an instance of WebsocketUserUpdateUser from a dict
websocket_user_update_user_from_dict = WebsocketUserUpdateUser.from_dict(websocket_user_update_user_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


