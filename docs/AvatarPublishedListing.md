# AvatarPublishedListing


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **str** |  | [optional] 
**display_name** | **str** |  | [optional] 
**image_id** | **str** |  | [optional] 
**listing_id** | **str** |  | [optional] 
**listing_type** | [**ProductListingType**](ProductListingType.md) |  | [optional] [default to ProductListingType.SUBSCRIPTION]
**price_tokens** | **int** |  | [optional] 

## Example

```python
from vrchatapi.models.avatar_published_listing import AvatarPublishedListing

# TODO update the JSON string below
json = "{}"
# create an instance of AvatarPublishedListing from a JSON string
avatar_published_listing_instance = AvatarPublishedListing.from_json(json)
# print the JSON string representation of the object
print(AvatarPublishedListing.to_json())

# convert the object into a dict
avatar_published_listing_dict = avatar_published_listing_instance.to_dict()
# create an instance of AvatarPublishedListing from a dict
avatar_published_listing_from_dict = AvatarPublishedListing.from_dict(avatar_published_listing_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


