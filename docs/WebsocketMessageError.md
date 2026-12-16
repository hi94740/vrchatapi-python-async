# WebsocketMessageError

A websocket message, which indicates that some sort of error has occurred

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**err** | **str** |  | 

## Example

```python
from vrchatapi.models.websocket_message_error import WebsocketMessageError

# TODO update the JSON string below
json = "{}"
# create an instance of WebsocketMessageError from a JSON string
websocket_message_error_instance = WebsocketMessageError.from_json(json)
# print the JSON string representation of the object
print(WebsocketMessageError.to_json())

# convert the object into a dict
websocket_message_error_dict = websocket_message_error_instance.to_dict()
# create an instance of WebsocketMessageError from a dict
websocket_message_error_from_dict = WebsocketMessageError.from_dict(websocket_message_error_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


