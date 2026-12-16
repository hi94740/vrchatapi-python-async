# NotificationV2DataGroupInvite


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**group_name** | **str** |  | 
**manager_user_display_name** | **str** |  | 

## Example

```python
from vrchatapi.models.notification_v2_data_group_invite import NotificationV2DataGroupInvite

# TODO update the JSON string below
json = "{}"
# create an instance of NotificationV2DataGroupInvite from a JSON string
notification_v2_data_group_invite_instance = NotificationV2DataGroupInvite.from_json(json)
# print the JSON string representation of the object
print(NotificationV2DataGroupInvite.to_json())

# convert the object into a dict
notification_v2_data_group_invite_dict = notification_v2_data_group_invite_instance.to_dict()
# create an instance of NotificationV2DataGroupInvite from a dict
notification_v2_data_group_invite_from_dict = NotificationV2DataGroupInvite.from_dict(notification_v2_data_group_invite_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


