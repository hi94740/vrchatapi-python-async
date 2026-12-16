# DeviceCodeApproved


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user** | [**CurrentUser**](CurrentUser.md) |  | 

## Example

```python
from vrchatapi.models.device_code_approved import DeviceCodeApproved

# TODO update the JSON string below
json = "{}"
# create an instance of DeviceCodeApproved from a JSON string
device_code_approved_instance = DeviceCodeApproved.from_json(json)
# print the JSON string representation of the object
print(DeviceCodeApproved.to_json())

# convert the object into a dict
device_code_approved_dict = device_code_approved_instance.to_dict()
# create an instance of DeviceCodeApproved from a dict
device_code_approved_from_dict = DeviceCodeApproved.from_dict(device_code_approved_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


