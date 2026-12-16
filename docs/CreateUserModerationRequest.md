# CreateUserModerationRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**expires** | **datetime** |  | [optional] 
**instance_id** | **str** | InstanceID can be \&quot;offline\&quot; on User profiles if you are not friends with that user and \&quot;private\&quot; if you are friends and user is in private instance. | [optional] 
**is_permanent** | **bool** |  | [optional] 
**reason** | **str** |  | 
**type** | [**CreateUserModerationRequestType**](CreateUserModerationRequestType.md) |  | 
**world_id** | **str** | WorldID be \&quot;offline\&quot; on User profiles if you are not friends with that user. | [optional] 

## Example

```python
from vrchatapi.models.create_user_moderation_request import CreateUserModerationRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateUserModerationRequest from a JSON string
create_user_moderation_request_instance = CreateUserModerationRequest.from_json(json)
# print the JSON string representation of the object
print(CreateUserModerationRequest.to_json())

# convert the object into a dict
create_user_moderation_request_dict = create_user_moderation_request_instance.to_dict()
# create an instance of CreateUserModerationRequest from a dict
create_user_moderation_request_from_dict = CreateUserModerationRequest.from_dict(create_user_moderation_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


