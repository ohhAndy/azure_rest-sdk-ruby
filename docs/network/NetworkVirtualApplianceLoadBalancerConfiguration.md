# AzureRest::NetworkVirtualApplianceLoadBalancerConfiguration

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **load_distribution** | **String** | The load distribution policy. Default uses a five-tuple hash of source IP, destination IP, source port, destination port, and protocol. SourceIP uses a two-tuple hash of source IP and destination IP. SourceIPProtocol uses a three-tuple hash of source IP, destination IP, and protocol. When omitted, Default is used. | [optional][default to &#39;Default&#39;] |
| **idle_timeout_in_minutes** | **Integer** | The idle timeout of the load-balancing rule, in minutes. When omitted, the managed NVA platform default of 5 minutes is used. Values outside 4 through 100 are rejected with HTTP 400 InvalidParameter. | [optional][default to 5] |

## Example

```ruby
require 'azure_rest'

instance = AzureRest::NetworkVirtualApplianceLoadBalancerConfiguration.new(
  load_distribution: null,
  idle_timeout_in_minutes: null
)
```

