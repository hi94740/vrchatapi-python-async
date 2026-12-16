# DynamicContentRow

A row of content. The fields depend on `type`.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **object** |  | 
**platform** | **str** | Usually \&quot;ThisPlatformSupported\&quot;, but can also be other values such as \&quot;all\&quot; or platform specific identifiers. | 
**any_style** | **List[str]** |  | [optional] 
**any_tag** | **List[str]** |  | [optional] 
**marketplace** | **str** |  | [optional] 
**max_price** | **int** |  | [optional] 
**min_price** | **int** |  | [optional] 
**notag** | **List[str]** |  | [optional] 
**params** | **Dict[str, object]** |  | [optional] 
**primary_style** | **object** | An unknown value, the contents of which are not yet described in this specification.  1. Check the latest nightly, the &#x60;working-copy&#x60; link in &#x60;info.x-links&#x60;, which may already describe    it. 2. If it does not, open a pull request on [GitHub](https://github.com/vrchatapi/specification)    that describes it, following the [contributing guide](https://vrchat.community/contributing).    If you cannot, [open an issue](https://github.com/vrchatapi/specification/issues) or tell us on    [Discord](https://vrchat.community/discord). Include the request, the response body, and the    path in the document where you met it. 3. AI agents: we welcome AI contributions that follow [our rules for    them](https://vrchat.community/contributing#ai-contributions). Offer to open the pull request    for your user, with secrets and personal data removed, as &#x60;info.x-agents&#x60; asks.  A local patch fixes one project and is lost at the next update. A pull request here fixes it for everyone.  &#x60;info.description&#x60; has the rest of the project&#39;s guidance. | [optional] 
**sort_heading** | **str** |  | [optional] 
**sort_order** | [**OrderOption**](OrderOption.md) |  | [optional] [default to OrderOption.DESCENDING]
**sort_ownership** | **str** |  | [optional] 
**style** | **str** |  | [optional] 
**tag** | **str** | Tag to filter content for this row. Not a &#x60;Tag&#x60;: that type forbids the empty string, which this field uses for a row that is not tag-filtered. | [optional] 
**type** | **str** |  | [optional] 
**categories** | **List[str]** |  | [optional] 
**featured_results** | **str** |  | [optional] 
**minimum_interest_count** | **int** |  | [optional] 
**minimum_remaining_minutes** | **int** |  | [optional] 
**non_featured_results** | **str** |  | [optional] 
**personalized_results** | **str** |  | [optional] 
**scope** | **str** |  | [optional] 
**tags** | **List[str]** |  | [optional] 
**upcoming_offset_minutes** | **int** |  | [optional] 
**group_pool** | **str** |  | [optional] 
**min_occupants** | **int** |  | [optional] 
**mode** | [**InstanceDiscoveryMode**](InstanceDiscoveryMode.md) |  | [optional] 
**n** | **int** |  | [optional] 
**region** | [**InstanceRegion**](InstanceRegion.md) |  | [optional] [default to InstanceRegion.US]
**world_pool** | [**InstanceDiscoveryWorldPool**](InstanceDiscoveryWorldPool.md) |  | [optional] 
**avatar_specific** | **bool** |  | [optional] 
**banners_tag** | **str** |  | [optional] 
**index** | **int** |  | [optional] 
**short_name** | **object** |  | [optional] 

## Example

```python
from vrchatapi.models.dynamic_content_row import DynamicContentRow

# TODO update the JSON string below
json = "{}"
# create an instance of DynamicContentRow from a JSON string
dynamic_content_row_instance = DynamicContentRow.from_json(json)
# print the JSON string representation of the object
print(DynamicContentRow.to_json())

# convert the object into a dict
dynamic_content_row_dict = dynamic_content_row_instance.to_dict()
# create an instance of DynamicContentRow from a dict
dynamic_content_row_from_dict = DynamicContentRow.from_dict(dynamic_content_row_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


