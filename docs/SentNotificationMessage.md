# SentNotificationMessage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**created_at** | **datetime** |  | 
**display_category** | **str** |  | 
**id** | **str** |  | 
**message** | **str** |  | 
**receiver_user_id** | **str** | A users unique ID, usually in the form of &#x60;usr_c1644b5b-3ca4-45b4-97c6-a2a0de70d469&#x60;. Legacy players can have old IDs in the form of &#x60;8JoV9XEdpo&#x60;. The ID can never be changed. | 
**sender_user_id** | **str** | A users unique ID, usually in the form of &#x60;usr_c1644b5b-3ca4-45b4-97c6-a2a0de70d469&#x60;. Legacy players can have old IDs in the form of &#x60;8JoV9XEdpo&#x60;. The ID can never be changed. | 
**sender_username** | **str** | The name of the user who sent the notification. | [optional] 
**details** | **object** |  | 
**type** | **str** |  | 

## Example

```python
from vrchatapi.models.sent_notification_message import SentNotificationMessage

# TODO update the JSON string below
json = "{}"
# create an instance of SentNotificationMessage from a JSON string
sent_notification_message_instance = SentNotificationMessage.from_json(json)
# print the JSON string representation of the object
print(SentNotificationMessage.to_json())

# convert the object into a dict
sent_notification_message_dict = sent_notification_message_instance.to_dict()
# create an instance of SentNotificationMessage from a dict
sent_notification_message_from_dict = SentNotificationMessage.from_dict(sent_notification_message_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


