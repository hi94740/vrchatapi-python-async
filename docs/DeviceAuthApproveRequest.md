# DeviceAuthApproveRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user_code** | **str** | The &#x60;userCode&#x60; of the device code to approve. | 

## Example

```python
from vrchatapi.models.device_auth_approve_request import DeviceAuthApproveRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DeviceAuthApproveRequest from a JSON string
device_auth_approve_request_instance = DeviceAuthApproveRequest.from_json(json)
# print the JSON string representation of the object
print(DeviceAuthApproveRequest.to_json())

# convert the object into a dict
device_auth_approve_request_dict = device_auth_approve_request_instance.to_dict()
# create an instance of DeviceAuthApproveRequest from a dict
device_auth_approve_request_from_dict = DeviceAuthApproveRequest.from_dict(device_auth_approve_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


