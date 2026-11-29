# AzureRest::PrivateEndpointConnectionListResult

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **value** | [**Array&lt;PrivateEndpointConnection&gt;**](PrivateEndpointConnection.md) | The collection value. | [optional] |
| **next_link** | **String** | The link to the next page, if any. Omitted when all results are returned in a single response. | [optional] |

## Example

```ruby
require 'azure_rest'

instance = AzureRest::PrivateEndpointConnectionListResult.new(
  value: null,
  next_link: null
)
```

