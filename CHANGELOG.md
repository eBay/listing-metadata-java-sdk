# ChangeLog

## 0.3.1 (12/18/2026)

### Changed

- Updated the `catalog` OpenAPI document to the latest definitions.
- Updated the `charity` OpenAPI document to the latest definitions.
- Updated the `metadata` OpenAPI document to the latest definitions.
- Updated the `taxonomy` OpenAPI document to the latest definitions.

### Dependencies

- Bumped `com.fasterxml.jackson.core:jackson-databind` from 2.22.4 to 2.23.1 to fix CVE-2026-142546 (SNYK-JAVA-COMFASTERXMLJACKSONCORE-24426171), an inefficient algorithmic complexity vulnerability in `AsPropertyTypeDeserializer` that lets deeply nested polymorphic JSON exhaust CPU and heap, and two deserialization of untrusted data vulnerabilities (CWE-502). This also bumps transitive `com.fasterxml.jackson.core:jackson-core` from 2.22.4 to 2.23.1 to fix an inefficient algorithmic complexity vulnerability.
- Bumped transitive `io.opentelemetry:opentelemetry-api` from 1.63.0 to 1.67.0 (via Kiota) to fix a regular expression denial of service (ReDoS) vulnerability.
- Bumped transitive `com.google.guava:guava` from 33.7.2-jre to 33.8.0-jre for Error Prone and NullAway to fix an inefficient algorithmic complexity vulnerability.

## 0.3.0 (11/26/2026)

### Added

- Local mock servers: a base URL may use plain `http` when its host is a loopback host (`127.0.0.1`, `::1` or `localhost`) that you also pass in `allowedHosts`, for example `List.of("127.0.0.1")`. Every other host still requires `https`. `ListingMetadataConfiguration.LOOPBACK_HOSTS` lists the loopback hosts.

### Changed

- Updated the `metadata` OpenAPI document to the latest definitions.
- `ListingMetadataConfiguration.isTrustedUrl` and the auth provider apply the same rule.
- Hosts are compared lowercased and without IPv6 brackets, so `[::1]` and `::1` match.
- A rejected base URL now says whether the scheme or the host is not trusted.

## 0.2.3 (10/28/2026)

### Dependencies

- Bumped `com.fasterxml.jackson.core:jackson-databind` from 2.22.3 to 2.22.4 to fix CVE-2026-110879 (GHSA-m8xf-2cr7-77ph), a critical `PolymorphicTypeValidator` bypass via generic type arguments that allows arbitrary class instantiation.

## 0.2.2 (10/15/2026)

### Dependencies

- DCCOMICS-21031: Bumped transitive `com.google.guava:guava` from 33.4.0-jre to 33.7.2-jre for Error Prone and NullAway to fix CVE-2026-102554 (SNYK-JAVA-COMGOOGLEGUAVA-20825054), an allocation of resources without limits vulnerability during deserialization.

## 0.2.1 (09/25/2026)

### Dependencies

- Bumped `com.fasterxml.jackson.core:jackson-databind` from 2.22.2 to 2.22.3.


## 0.2.0 (09/14/2026)

### Breaking changes

#### Changed signatures

`CatalogClient`:

| Operation | Previous parameters | Current parameters |
| --- | --- | --- |
| `getProductAsync` | `(String epid, String accessToken, RequestOptions requestOptions)` | `(String epid, String xEBAYCMARKETPLACEID, String accessToken, RequestOptions requestOptions)` |
| `searchAsync` | `(String aspectFilter, String categoryIds, String fieldgroups, String gtin, String limit, String mpn, String offset, String q, String accessToken, RequestOptions requestOptions)` | `(String aspectFilter, String categoryIds, String fieldgroups, String gtin, String limit, String mpn, String offset, String q, String xEBAYCMARKETPLACEID, String accessToken, RequestOptions requestOptions)` |

`CharityClient`:

| Operation | Previous parameters | Current parameters |
| --- | --- | --- |
| `getCharityOrgAsync` | `(String charityOrgId, String accessToken, RequestOptions requestOptions)` | `(String charityOrgId, String xEBAYCMARKETPLACEID, String accessToken, RequestOptions requestOptions)` |
| `getCharityOrgsAsync` | `(String limit, String offset, String q, String registrationIds, String accessToken, RequestOptions requestOptions)` | `(String limit, String offset, String q, String registrationIds, String xEBAYCMARKETPLACEID, String accessToken, RequestOptions requestOptions)` |

`MetadataClient`:

| Operation | Previous parameters | Current parameters |
| --- | --- | --- |
| `getAutomotivePartsCompatibilityPoliciesAsync` | `(String marketplaceId, String filter, String accessToken, RequestOptions requestOptions)` | `(String marketplaceId, String filter, String acceptEncoding, String accessToken, RequestOptions requestOptions)` |
| `getCategoryPoliciesAsync` | `(String marketplaceId, String filter, String accessToken, RequestOptions requestOptions)` | `(String marketplaceId, String filter, String acceptLanguage, String accessToken, RequestOptions requestOptions)` |
| `getClassifiedAdPoliciesAsync` | `(String marketplaceId, String filter, String accessToken, RequestOptions requestOptions)` | `(String marketplaceId, String filter, String acceptLanguage, String accessToken, RequestOptions requestOptions)` |
| `getCompatibilitiesBySpecificationAsync` | `(SpecificationRequest body, String accessToken, RequestOptions requestOptions)` | `(SpecificationRequest body, String xEBAYCMARKETPLACEID, String accessToken, RequestOptions requestOptions)` |
| `getCompatibilityPropertyNamesAsync` | `(PropertyNamesRequest body, String accessToken, RequestOptions requestOptions)` | `(PropertyNamesRequest body, String xEBAYCMARKETPLACEID, String accessToken, RequestOptions requestOptions)` |
| `getCompatibilityPropertyValuesAsync` | `(PropertyValuesRequest body, String accessToken, RequestOptions requestOptions)` | `(PropertyValuesRequest body, String xEBAYCMARKETPLACEID, String accessToken, RequestOptions requestOptions)` |
| `getCurrenciesAsync` | `(String marketplaceId, String accessToken, RequestOptions requestOptions)` | `(String marketplaceId, String acceptLanguage, String accessToken, RequestOptions requestOptions)` |
| `getExcludeShippingLocationsAsync` | `(String marketplaceId, String accessToken, RequestOptions requestOptions)` | `(String marketplaceId, String acceptLanguage, String accessToken, RequestOptions requestOptions)` |
| `getExtendedProducerResponsibilityPoliciesAsync` | `(String marketplaceId, String filter, String accessToken, RequestOptions requestOptions)` | `(String marketplaceId, String filter, String acceptEncoding, String acceptLanguage, String accessToken, RequestOptions requestOptions)` |
| `getHandlingTimesAsync` | `(String marketplaceId, String accessToken, RequestOptions requestOptions)` | `(String marketplaceId, String acceptLanguage, String accessToken, RequestOptions requestOptions)` |
| `getHazardousMaterialsLabelsAsync` | `(String marketplaceId, String accessToken, RequestOptions requestOptions)` | `(String marketplaceId, String acceptLanguage, String accessToken, RequestOptions requestOptions)` |
| `getItemConditionPoliciesAsync` | `(String marketplaceId, String filter, String accessToken, RequestOptions requestOptions)` | `(String marketplaceId, String filter, String acceptEncoding, String acceptLanguage, String accessToken, RequestOptions requestOptions)` |
| `getListingStructurePoliciesAsync` | `(String marketplaceId, String filter, String accessToken, RequestOptions requestOptions)` | `(String marketplaceId, String filter, String acceptEncoding, String acceptLanguage, String accessToken, RequestOptions requestOptions)` |
| `getListingTypePoliciesAsync` | `(String marketplaceId, String filter, String accessToken, RequestOptions requestOptions)` | `(String marketplaceId, String filter, String acceptLanguage, String accessToken, RequestOptions requestOptions)` |
| `getMotorsListingPoliciesAsync` | `(String marketplaceId, String filter, String accessToken, RequestOptions requestOptions)` | `(String marketplaceId, String filter, String acceptLanguage, String accessToken, RequestOptions requestOptions)` |
| `getMultiCompatibilityPropertyValuesAsync` | `(MultiCompatibilityPropertyValuesRequest body, String accessToken, RequestOptions requestOptions)` | `(MultiCompatibilityPropertyValuesRequest body, String xEBAYCMARKETPLACEID, String accessToken, RequestOptions requestOptions)` |
| `getNegotiatedPricePoliciesAsync` | `(String marketplaceId, String filter, String accessToken, RequestOptions requestOptions)` | `(String marketplaceId, String filter, String acceptEncoding, String acceptLanguage, String accessToken, RequestOptions requestOptions)` |
| `getProductCompatibilitiesAsync` | `(ProductRequest body, String accessToken, RequestOptions requestOptions)` | `(ProductRequest body, String xEBAYCMARKETPLACEID, String accessToken, RequestOptions requestOptions)` |
| `getRegulatoryPoliciesAsync` | `(String marketplaceId, String filter, String accessToken, RequestOptions requestOptions)` | `(String marketplaceId, String filter, String acceptLanguage, String accessToken, RequestOptions requestOptions)` |
| `getReturnPoliciesAsync` | `(String marketplaceId, String filter, String accessToken, RequestOptions requestOptions)` | `(String marketplaceId, String filter, String acceptEncoding, String acceptLanguage, String accessToken, RequestOptions requestOptions)` |
| `getShippingCarriersAsync` | `(String marketplaceId, String accessToken, RequestOptions requestOptions)` | `(String marketplaceId, String acceptLanguage, String accessToken, RequestOptions requestOptions)` |
| `getShippingLocationsAsync` | `(String marketplaceId, String accessToken, RequestOptions requestOptions)` | `(String marketplaceId, String acceptLanguage, String accessToken, RequestOptions requestOptions)` |
| `getShippingPoliciesAsync` | `(String marketplaceId, String filter, String accessToken, RequestOptions requestOptions)` | `(String marketplaceId, String filter, String acceptLanguage, String accessToken, RequestOptions requestOptions)` |
| `getShippingServicesAsync` | `(String marketplaceId, String accessToken, RequestOptions requestOptions)` | `(String marketplaceId, String acceptLanguage, String accessToken, RequestOptions requestOptions)` |
| `getSiteVisibilityPoliciesAsync` | `(String marketplaceId, String filter, String accessToken, RequestOptions requestOptions)` | `(String marketplaceId, String filter, String acceptLanguage, String accessToken, RequestOptions requestOptions)` |

`TaxonomyClient`:

| Operation | Previous parameters | Current parameters |
| --- | --- | --- |
| `getCategorySubtreeAsync` | `(String categoryTreeId, String categoryId, String accessToken, RequestOptions requestOptions)` | `(String categoryTreeId, String categoryId, String acceptEncoding, String accessToken, RequestOptions requestOptions)` |
| `getCategoryTreeAsync` | `(String categoryTreeId, String accessToken, RequestOptions requestOptions)` | `(String categoryTreeId, String acceptEncoding, String accessToken, RequestOptions requestOptions)` |

### Added

- `MetadataClient.getMinimumListingPricePoliciesAsync`.