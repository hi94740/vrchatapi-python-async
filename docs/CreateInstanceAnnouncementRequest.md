# CreateInstanceAnnouncementRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**image_id** | **str** |  | [optional] 
**image_version** | **int** |  | [optional] 
**message** | **str** |  | 
**title** | **str** |  | 

## Example

```python
from vrchatapi.models.create_instance_announcement_request import CreateInstanceAnnouncementRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateInstanceAnnouncementRequest from a JSON string
create_instance_announcement_request_instance = CreateInstanceAnnouncementRequest.from_json(json)
# print the JSON string representation of the object
print(CreateInstanceAnnouncementRequest.to_json())

# convert the object into a dict
create_instance_announcement_request_dict = create_instance_announcement_request_instance.to_dict()
# create an instance of CreateInstanceAnnouncementRequest from a dict
create_instance_announcement_request_from_dict = CreateInstanceAnnouncementRequest.from_dict(create_instance_announcement_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


