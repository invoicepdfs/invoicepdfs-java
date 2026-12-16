# LogsApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**listLogs**](LogsApi.md#listLogs) | **GET** /api/v1/logs | List Logs |


<a id="listLogs"></a>
# **listLogs**
> ApiRequestLogsListResponse listLogs(status, limit)

List Logs

Recent API requests made with your keys, newest first.  Method, path, status, duration and the request and response bodies, so you can see what an integration actually sent rather than what it meant to.  Filter to &#x60;success&#x60; or &#x60;error&#x60; with &#x60;status&#x60;. How long these are kept depends on the plan — &#x60;get_usage_limits&#x60; reports the retention.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.LogsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    LogsApi apiInstance = new LogsApi(defaultClient);
    String status = ""; // String | `success` for requests answered below 400, `error` for 400 and above. Omit it for both.
    Integer limit = 100; // Integer | How many items to return in this page. Fewer come back on the last page.
    try {
      ApiRequestLogsListResponse result = apiInstance.listLogs(status, limit);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling LogsApi#listLogs");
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
| **status** | **String**| &#x60;success&#x60; for requests answered below 400, &#x60;error&#x60; for 400 and above. Omit it for both. | [optional] [default to ] |
| **limit** | **Integer**| How many items to return in this page. Fewer come back on the last page. | [optional] [default to 100] |

### Return type

[**ApiRequestLogsListResponse**](ApiRequestLogsListResponse.md)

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

