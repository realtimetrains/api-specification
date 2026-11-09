# Realtime Trains API specification

This repository contains the implemented specification for the next generation of the Realtime Trains API.

[You can view a UI view of the specification here.](https://realtimetrains.github.io/api-specification/)

You can find a [changelog here](CHANGELOG.md).

## Contributing

We welcome contributions, suggestions and change requests to this specification. Please suggest these via issues on the repository.

_Do not_ request changes through documentation changes via pull requests, these **will** be closed without review. 

## Access Control

API authentication is performed through a *Bearer* token authentication. You may either hold a long-life refresh or access token. When you are provided with the key, it will be made clear what you hold.

**It is a requirement that no token is placed in a distributable user application unless specifically authorised by us.** End-user applications are expected to proxy their requests through a server-side application such that token is not available publicly. If we identify a token is in a downstream user application, it **will** be revoked.

### Long-life Access Token

If you hold a long-life access token, you do not need to refresh or update your token unless it reaches its expiry. You can request a new token by contacting the RTT Team at hello@realtimetrains.com.

### Refresh Token

If you have a refresh token, you will need to periodically request an access token. You can do this through the `/api/get_access_token` endpoint. This will issue you an access token that is valid until the time defined in `validUntil`. It will also tell you your entitlements.

### Understanding your entitlements

An access token does not grant access to all functionality of the API. Entitlements can restrict access to namespaces and/or functionality, such as access to detailed information or Know Your Train data.

When you have a valid access token, your entitlements can be found through the `/api/info` endpoint. 

By default, all tokens issued have access to the gb-nr namespace with no entitlements. Our [paid subscription packages](https://www.realtimetrains.co.uk/about/developer/) can add further entitlements. 

**Note**: if you have the detailed mode entitlement, _you still need to request detailed mode on your queries_ if you want detailed mode responses.

#### Available Entitlements

The below section includes a list of most available entitlements within the API. Not all entitlements are available to all users. Some entitlements are retained for RTT use only and are not detailed here. 

* `allowDetailed` - enables detailed mode
* `allowAllocations` - allows access to all allocations on train service and location line up searches
* `allowAllocationsPassenger` - as above, except restricted to train operators only available via Open Data Gemini
* `allowAllocationComponents` - includes individual vehicle components of allocation data such as vehicle numbers 
* `allowFullAllocationListing` - entitles access to the allocations by service/class endpoints. This may be restricted by train operator.
* `allowFullAllocationListingPassenger` - as above, except restricted to train operators only available via Open Data Gemini 
* `allowFreightAllocations` - requires allowAllocations, additionally provides allocations for freight trains 
* `allowFreightAllocationComponents` - like `allowAllocationComponents`, provides individual vehicle data. 
* `showEstimateTimeIfNoReport` - feature flag, RTT will compute an estimated time in 'No report' scenarios where possible and train still considered en-route.

Some entitlements, particularly allocations if not open data, require consent from the train operator with which data is being required.

The following entitlements are only available through an enterprise plan: `allowAllocations`, `allowAllocationComponents`, `allowFullAllocationListing`, `allowFreightAllocations`, `allowFreightAllocationComponents` and `showEstimateTimeIfNoReport`.

## Getting an access token

You can sign up to the next-generation API at https://api-portal.rtt.io. It requires a RTT unified login account.

For users with access to endpoints at https://secure.realtimetrains.co.uk, you will be contacted individually.

## Versioning

The API is updated frequently and is versioned such that you can fix yourself to a defined version.

You can request a specific version of the API by either:
* sending a `Version` header in your HTTP request, or
* sending a `version` GET parameter in your HTTP URI.

If you do not send a version request, you will automatically receive the latest version of the API.

You can find the version identifier you are currently using on the `version` property in the `/api/info` endpoint.

## Rate Limiting

All API responses include rate limit headers to help you manage your usage. Headers are suffixed with a dimension: `Minute`, `Hour`, `Day` or `Week`.

| Header | Description |
|---|---|
| `X-RateLimit-Limit-<dimension>` | Maximum number of requests permitted in the given dimension |
| `X-RateLimit-Remaining-<dimension>` | Number of requests remaining in the given dimension |

For example, `X-RateLimit-Limit-Hour` and `X-RateLimit-Remaining-Hour`.

If you exceed your rate limit, a `429 Too Many Requests` response will be returned with a `Retry-After` header indicating the number of seconds until you can retry.

You cannot access your rate limit usage from the API dashboard.

## Handling Text Content

Responses are always JSON (`Content-Type: application/json`) and all string values are sent in plain text with no HTML encoding. Some text originates from our [public reference data](https://github.com/realtimetrains/nr-reference-data) and can change at any time. We recommend that you appropriately escape any string inputs. 

## API Transition

All existing APIs are now deprecated following the release of the new API portal. No further updates will be made to the existing portals or services.

### Deprecation and shut-down dates

* https://api.rtt.io is now closed.
* https://secure.realtimetrains.co.uk (supported API) will be turned off on:
  * No cost access: 31 December 2026
  * Commercial access: 31 March 2027

If you are not sure what category you are under, contact us at hello@realtimetrains.com.

## Discussion

Discussion of these changes with the RTT Team can be made on our [Discord server](https://discord.gg/mh3Rm9g9rG) in the #rtt-api-ng channel.