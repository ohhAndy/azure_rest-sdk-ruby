# AzureRest::PrivateLinkResourcesListResult

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **value** | [**Array&lt;PrivateLinkResource&gt;**](PrivateLinkResource.md) | The collection value. | [optional] |
| **next_link** | **String** | The link to the next page, if any. Omitted when all results are returned in a single response. | [optional] |

## Example

```ruby
require 'azure_rest'

instance = AzureRest::PrivateLinkResourcesListResult.new(
  value: null,
  next_link: null
)
```

