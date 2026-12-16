# SetWorldRatingRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | [**WorldRatingValue**](WorldRatingValue.md) |  | 

## Example

```python
from vrchatapi.models.set_world_rating_request import SetWorldRatingRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SetWorldRatingRequest from a JSON string
set_world_rating_request_instance = SetWorldRatingRequest.from_json(json)
# print the JSON string representation of the object
print(SetWorldRatingRequest.to_json())

# convert the object into a dict
set_world_rating_request_dict = set_world_rating_request_instance.to_dict()
# create an instance of SetWorldRatingRequest from a dict
set_world_rating_request_from_dict = SetWorldRatingRequest.from_dict(set_world_rating_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


