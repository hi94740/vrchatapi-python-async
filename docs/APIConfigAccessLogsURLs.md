# APIConfigAccessLogsURLs


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**default** | **str** |  | [optional] 
**pico** | **str** |  | [optional] 
**quest** | **str** |  | [optional] 
**xr_elite** | **str** |  | [optional] 

## Example

```python
from vrchatapi.models.api_config_access_logs_urls import APIConfigAccessLogsURLs

# TODO update the JSON string below
json = "{}"
# create an instance of APIConfigAccessLogsURLs from a JSON string
api_config_access_logs_urls_instance = APIConfigAccessLogsURLs.from_json(json)
# print the JSON string representation of the object
print(APIConfigAccessLogsURLs.to_json())

# convert the object into a dict
api_config_access_logs_urls_dict = api_config_access_logs_urls_instance.to_dict()
# create an instance of APIConfigAccessLogsURLs from a dict
api_config_access_logs_urls_from_dict = APIConfigAccessLogsURLs.from_dict(api_config_access_logs_urls_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


