# CheckDeviceCodeRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**device_code** | **str** |  | 

## Example

```python
from vrchatapi.models.check_device_code_request import CheckDeviceCodeRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CheckDeviceCodeRequest from a JSON string
check_device_code_request_instance = CheckDeviceCodeRequest.from_json(json)
# print the JSON string representation of the object
print(CheckDeviceCodeRequest.to_json())

# convert the object into a dict
check_device_code_request_dict = check_device_code_request_instance.to_dict()
# create an instance of CheckDeviceCodeRequest from a dict
check_device_code_request_from_dict = CheckDeviceCodeRequest.from_dict(check_device_code_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


