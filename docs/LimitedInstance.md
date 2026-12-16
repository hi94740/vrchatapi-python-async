# LimitedInstance


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**access_type** | **str** | &#x60;type&#x60;, &#x60;groupAccessType&#x60; and &#x60;canRequestInvite&#x60; folded into one value.  | &#x60;type&#x60; | &#x60;groupAccessType&#x60; | &#x60;canRequestInvite&#x60; | &#x60;accessType&#x60; | | --- | --- | --- | --- | | &#x60;public&#x60; | | | &#x60;public&#x60; | | &#x60;friends&#x60; | | | &#x60;friends&#x60; | | &#x60;hidden&#x60; | | | &#x60;friendsPlus&#x60; | | &#x60;private&#x60; | | &#x60;false&#x60; | &#x60;invite&#x60; | | &#x60;private&#x60; | | &#x60;true&#x60; | &#x60;invitePlus&#x60; | | &#x60;group&#x60; | &#x60;public&#x60; | | &#x60;groupPublic&#x60; | | &#x60;group&#x60; | &#x60;plus&#x60; | | &#x60;groupPlus&#x60; | | &#x60;group&#x60; | &#x60;members&#x60; | | &#x60;group&#x60; | | 
**active** | **bool** |  | [default to True]
**calendar_entry_id** | **str** |  | 
**capacity** | **int** |  | 
**category_id** | **str** |  | 
**creation_languages** | **List[str]** | The &#x60;languages&#x60; the instance was created with. | 
**description** | **str** |  | 
**disabled_prop_abilities** | **List[str]** |  | 
**display_name** | **str** |  | [optional] 
**display_vibe_id** | **str** |  | 
**dominant_language** | **str** | A BCP-47 language tag. | 
**friend_icons** | **List[object]** |  | 
**friend_occupants** | **List[object]** |  | 
**full** | **bool** |  | [default to False]
**group_access_type** | [**GroupAccessType**](GroupAccessType.md) |  | [optional] [default to GroupAccessType.MEMBERS]
**has_capacity_for_you** | **bool** |  | [optional] 
**id** | **str** | InstanceID can be \&quot;offline\&quot; on User profiles if you are not friends with that user and \&quot;private\&quot; if you are friends and user is in private instance. | 
**instance_id** | **str** | InstanceID can be \&quot;offline\&quot; on User profiles if you are not friends with that user and \&quot;private\&quot; if you are friends and user is in private instance. | 
**language_ratio** | **Dict[str, object]** |  | 
**languages** | **List[str]** | The keys of languageRatio, ordered by their share of the instance. | 
**languages_iso639** | **List[str]** |  | 
**location** | **str** | Represents a unique location, consisting of a world identifier and an instance identifier, or \&quot;offline\&quot; if the user is not on your friends list. | 
**minimum_avatar_performance** | **str** |  | 
**n_users** | **int** |  | 
**owner_icon_url** | **str** | The icon of the group &#x60;ownerId&#x60; names, or &#x60;null&#x60; when &#x60;ownerId&#x60; is. | 
**owner_id** | **str** | A groupId if the instance type is \&quot;group\&quot;, null if instance type is public, or a userId otherwise | 
**owner_name** | **str** | The &#x60;name&#x60; of the group &#x60;ownerId&#x60; names, or &#x60;null&#x60; when &#x60;ownerId&#x60; is. | 
**permanent** | **bool** |  | [default to False]
**photon_region** | [**Region**](Region.md) |  | [default to Region.US]
**platforms** | [**InstancePlatforms**](InstancePlatforms.md) |  | 
**queue_enabled** | **bool** |  | 
**queue_size** | **int** |  | 
**recommended_capacity** | **int** |  | 
**region** | [**InstanceRegion**](InstanceRegion.md) |  | [default to InstanceRegion.US]
**role_restricted** | **bool** |  | [optional] 
**short_name** | **str** |  | 
**tags** | **List[str]** | The tags array on Instances usually contain the language tags of the people in the instance.  | 
**type** | [**InstanceType**](InstanceType.md) |  | 
**user_count** | **int** |  | 
**user_icons** | **List[Optional[str]]** |  | 
**vibe_ids** | **List[str]** |  | 
**world** | [**World**](World.md) |  | 
**world_id** | **str** | WorldID be \&quot;offline\&quot; on User profiles if you are not friends with that user. | 

## Example

```python
from vrchatapi.models.limited_instance import LimitedInstance

# TODO update the JSON string below
json = "{}"
# create an instance of LimitedInstance from a JSON string
limited_instance_instance = LimitedInstance.from_json(json)
# print the JSON string representation of the object
print(LimitedInstance.to_json())

# convert the object into a dict
limited_instance_dict = limited_instance_instance.to_dict()
# create an instance of LimitedInstance from a dict
limited_instance_from_dict = LimitedInstance.from_dict(limited_instance_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


