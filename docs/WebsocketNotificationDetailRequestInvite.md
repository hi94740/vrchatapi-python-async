# WebsocketNotificationDetailRequestInvite


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**created_at** | **datetime** |  | 
**display_category** | **str** |  | 
**id** | **str** |  | 
**message** | **str** |  | 
**receiver_user_id** | **str** | A users unique ID, usually in the form of &#x60;usr_c1644b5b-3ca4-45b4-97c6-a2a0de70d469&#x60;. Legacy players can have old IDs in the form of &#x60;8JoV9XEdpo&#x60;. The ID can never be changed. | [optional] 
**seen** | **bool** | Not included in notification objects received from the Websocket API | [optional] [default to False]
**sender_user_id** | **str** | A users unique ID, usually in the form of &#x60;usr_c1644b5b-3ca4-45b4-97c6-a2a0de70d469&#x60;. Legacy players can have old IDs in the form of &#x60;8JoV9XEdpo&#x60;. The ID can never be changed. | 
**sender_username** | **str** | The name of the user who sent the notification. | [optional] 
**details** | [**NotificationDetailRequestInvite**](NotificationDetailRequestInvite.md) |  | 
**type** | **str** |  | 

## Example

```python
from vrchatapi.models.websocket_notification_detail_request_invite import WebsocketNotificationDetailRequestInvite

# TODO update the JSON string below
json = "{}"
# create an instance of WebsocketNotificationDetailRequestInvite from a JSON string
websocket_notification_detail_request_invite_instance = WebsocketNotificationDetailRequestInvite.from_json(json)
# print the JSON string representation of the object
print(WebsocketNotificationDetailRequestInvite.to_json())

# convert the object into a dict
websocket_notification_detail_request_invite_dict = websocket_notification_detail_request_invite_instance.to_dict()
# create an instance of WebsocketNotificationDetailRequestInvite from a dict
websocket_notification_detail_request_invite_from_dict = WebsocketNotificationDetailRequestInvite.from_dict(websocket_notification_detail_request_invite_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


