# WorldRating


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | [**WorldRatingValue**](WorldRatingValue.md) |  | 

## Example

```python
from vrchatapi.models.world_rating import WorldRating

# TODO update the JSON string below
json = "{}"
# create an instance of WorldRating from a JSON string
world_rating_instance = WorldRating.from_json(json)
# print the JSON string representation of the object
print(WorldRating.to_json())

# convert the object into a dict
world_rating_dict = world_rating_instance.to_dict()
# create an instance of WorldRating from a dict
world_rating_from_dict = WorldRating.from_dict(world_rating_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


