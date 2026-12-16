# WebsocketInstanceClosed


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instance_location** | **str** | Represents a unique location, consisting of a world identifier and an instance identifier, or \&quot;offline\&quot; if the user is not on your friends list. | 

## Example

```python
from vrchatapi.models.websocket_instance_closed import WebsocketInstanceClosed

# TODO update the JSON string below
json = "{}"
# create an instance of WebsocketInstanceClosed from a JSON string
websocket_instance_closed_instance = WebsocketInstanceClosed.from_json(json)
# print the JSON string representation of the object
print(WebsocketInstanceClosed.to_json())

# convert the object into a dict
websocket_instance_closed_dict = websocket_instance_closed_instance.to_dict()
# create an instance of WebsocketInstanceClosed from a dict
websocket_instance_closed_from_dict = WebsocketInstanceClosed.from_dict(websocket_instance_closed_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


