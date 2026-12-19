# BusinessProfilesApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createBusinessProfile**](BusinessProfilesApi.md#createBusinessProfile) | **POST** /api/v1/business-profiles | Create Business Profile |
| [**deleteBusinessProfile**](BusinessProfilesApi.md#deleteBusinessProfile) | **DELETE** /api/v1/business-profiles/{business_profile_id} | Delete Business Profile |
| [**getBusinessProfile**](BusinessProfilesApi.md#getBusinessProfile) | **GET** /api/v1/business-profiles/{business_profile_id} | Get Business Profile |
| [**listBusinessProfiles**](BusinessProfilesApi.md#listBusinessProfiles) | **GET** /api/v1/business-profiles | List Business Profiles |
| [**updateBusinessProfile**](BusinessProfilesApi.md#updateBusinessProfile) | **PATCH** /api/v1/business-profiles/{business_profile_id} | Update Business Profile |


<a id="createBusinessProfile"></a>
# **createBusinessProfile**
> BusinessProfileResponse createBusinessProfile(businessProfileCreate, idempotencyKey)

Create Business Profile

Create an identity to issue documents as — the seller — and return it with its &#x60;id&#x60;.  Do this once, before the first stored document: creating a document or a recurring schedule needs a &#x60;business_profile_id&#x60;. Check &#x60;list_business_profiles&#x60; first; every call creates a new profile. Stateless rendering does not need one — it takes the seller inline.  Only &#x60;legal_name&#x60; is required. &#x60;legal_name&#x60;, &#x60;tax_id&#x60;, address and bank details are what prints as the issuer and what an e-invoicing ruleset checks. Every field can be changed later with &#x60;update_business_profile&#x60;. Send an &#x60;Idempotency-Key&#x60; to make a retry safe.  Returns &#x60;data&#x60;, the stored profile, whose &#x60;id&#x60; (starts &#x60;biz_&#x60;) is the &#x60;business_profile_id&#x60; to pass on.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.BusinessProfilesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    BusinessProfilesApi apiInstance = new BusinessProfilesApi(defaultClient);
    BusinessProfileCreate businessProfileCreate = new BusinessProfileCreate(); // BusinessProfileCreate | 
    String idempotencyKey = "idempotencyKey_example"; // String | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection.
    try {
      BusinessProfileResponse result = apiInstance.createBusinessProfile(businessProfileCreate, idempotencyKey);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling BusinessProfilesApi#createBusinessProfile");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **businessProfileCreate** | [**BusinessProfileCreate**](BusinessProfileCreate.md)|  | |
| **idempotencyKey** | **String**| Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] |

### Return type

[**BusinessProfileResponse**](BusinessProfileResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |

<a id="deleteBusinessProfile"></a>
# **deleteBusinessProfile**
> SimpleBoolResponse deleteBusinessProfile(businessProfileId)

Delete Business Profile

Remove a business profile.  &#x60;409&#x60; if any document was issued under it, naming what still points at it.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.BusinessProfilesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    BusinessProfilesApi apiInstance = new BusinessProfilesApi(defaultClient);
    String businessProfileId = "businessProfileId_example"; // String | The business profile's `id` (starts `biz_`), as returned when it was created or listed.
    try {
      SimpleBoolResponse result = apiInstance.deleteBusinessProfile(businessProfileId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling BusinessProfilesApi#deleteBusinessProfile");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **businessProfileId** | **String**| The business profile&#39;s &#x60;id&#x60; (starts &#x60;biz_&#x60;), as returned when it was created or listed. | |

### Return type

[**SimpleBoolResponse**](SimpleBoolResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **409** | The profile is named on documents or recurring invoices. &#x60;details.referenced_by&#x60; counts each one. |  -  |
| **422** | Validation Error |  -  |

<a id="getBusinessProfile"></a>
# **getBusinessProfile**
> BusinessProfileResponse getBusinessProfile(businessProfileId)

Get Business Profile

One business profile.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.BusinessProfilesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    BusinessProfilesApi apiInstance = new BusinessProfilesApi(defaultClient);
    String businessProfileId = "businessProfileId_example"; // String | The business profile's `id` (starts `biz_`), as returned when it was created or listed.
    try {
      BusinessProfileResponse result = apiInstance.getBusinessProfile(businessProfileId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling BusinessProfilesApi#getBusinessProfile");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **businessProfileId** | **String**| The business profile&#39;s &#x60;id&#x60; (starts &#x60;biz_&#x60;), as returned when it was created or listed. | |

### Return type

[**BusinessProfileResponse**](BusinessProfileResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |

<a id="listBusinessProfiles"></a>
# **listBusinessProfiles**
> BusinessProfilesListResponse listBusinessProfiles(limit, cursor, search)

List Business Profiles

List the identities you issue documents as — the seller side — newest first.  Use it to find the &#x60;business_profile_id&#x60; that creating a document or a recurring schedule needs; create one with &#x60;create_business_profile&#x60; if the list is empty, and &#x60;search&#x60; by name to find a particular one. One profile per entity you bill from: two trading names or two tax registrations need two. How documents look is a branding profile, not this.  Returns &#x60;data&#x60;, a page of full profiles (legal name, tax id, address, bank account, electronic address), and &#x60;pagination&#x60;; while &#x60;pagination.has_more&#x60; is true, pass &#x60;pagination.next_cursor&#x60; as &#x60;cursor&#x60; for the next page.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.BusinessProfilesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    BusinessProfilesApi apiInstance = new BusinessProfilesApi(defaultClient);
    Integer limit = 50; // Integer | How many items to return in this page. Fewer come back on the last page.
    String cursor = "cursor_example"; // String | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages.
    String search = "search_example"; // String | Only profiles whose name, legal name, email or tax id contains this text, ignoring case. Use it to check whether a profile exists before creating one. Omit it to list every profile.
    try {
      BusinessProfilesListResponse result = apiInstance.listBusinessProfiles(limit, cursor, search);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling BusinessProfilesApi#listBusinessProfiles");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **limit** | **Integer**| How many items to return in this page. Fewer come back on the last page. | [optional] [default to 50] |
| **cursor** | **String**| Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional] |
| **search** | **String**| Only profiles whose name, legal name, email or tax id contains this text, ignoring case. Use it to check whether a profile exists before creating one. Omit it to list every profile. | [optional] |

### Return type

[**BusinessProfilesListResponse**](BusinessProfilesListResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |

<a id="updateBusinessProfile"></a>
# **updateBusinessProfile**
> BusinessProfileResponse updateBusinessProfile(businessProfileId, businessProfilePatch, idempotencyKey)

Update Business Profile

Change a business profile.  Only the fields you send are changed. Documents already issued keep the issuer details they carried at the time.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.BusinessProfilesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    BusinessProfilesApi apiInstance = new BusinessProfilesApi(defaultClient);
    String businessProfileId = "businessProfileId_example"; // String | The business profile's `id` (starts `biz_`), as returned when it was created or listed.
    BusinessProfilePatch businessProfilePatch = new BusinessProfilePatch(); // BusinessProfilePatch | 
    String idempotencyKey = "idempotencyKey_example"; // String | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection.
    try {
      BusinessProfileResponse result = apiInstance.updateBusinessProfile(businessProfileId, businessProfilePatch, idempotencyKey);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling BusinessProfilesApi#updateBusinessProfile");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **businessProfileId** | **String**| The business profile&#39;s &#x60;id&#x60; (starts &#x60;biz_&#x60;), as returned when it was created or listed. | |
| **businessProfilePatch** | [**BusinessProfilePatch**](BusinessProfilePatch.md)|  | |
| **idempotencyKey** | **String**| Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] |

### Return type

[**BusinessProfileResponse**](BusinessProfileResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |

