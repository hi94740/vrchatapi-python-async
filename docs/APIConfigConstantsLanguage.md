# APIConfigConstantsLanguage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**spoken_language_options** | **Dict[str, str]** |  | [optional] 

## Example

```python
from vrchatapi.models.api_config_constants_language import APIConfigConstantsLanguage

# TODO update the JSON string below
json = "{}"
# create an instance of APIConfigConstantsLanguage from a JSON string
api_config_constants_language_instance = APIConfigConstantsLanguage.from_json(json)
# print the JSON string representation of the object
print(APIConfigConstantsLanguage.to_json())

# convert the object into a dict
api_config_constants_language_dict = api_config_constants_language_instance.to_dict()
# create an instance of APIConfigConstantsLanguage from a dict
api_config_constants_language_from_dict = APIConfigConstantsLanguage.from_dict(api_config_constants_language_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


