# WebsocketEconomyUpdate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dirty_purchases** | **bool** |  | 

## Example

```python
from vrchatapi.models.websocket_economy_update import WebsocketEconomyUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of WebsocketEconomyUpdate from a JSON string
websocket_economy_update_instance = WebsocketEconomyUpdate.from_json(json)
# print the JSON string representation of the object
print(WebsocketEconomyUpdate.to_json())

# convert the object into a dict
websocket_economy_update_dict = websocket_economy_update_instance.to_dict()
# create an instance of WebsocketEconomyUpdate from a dict
websocket_economy_update_from_dict = WebsocketEconomyUpdate.from_dict(websocket_economy_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


