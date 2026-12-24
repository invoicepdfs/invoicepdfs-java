# ComplianceApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**downloadDocumentXml**](ComplianceApi.md#downloadDocumentXml) | **GET** /api/v1/documents/{document_id}/xml | Download Document Xml |
| [**renderDocumentXml**](ComplianceApi.md#renderDocumentXml) | **POST** /api/v1/documents/xml | Render Document Xml |
| [**validateCompliance**](ComplianceApi.md#validateCompliance) | **POST** /api/v1/documents/validate-compliance | Validate Compliance |


<a id="downloadDocumentXml"></a>
# **downloadDocumentXml**
> String downloadDocumentXml(documentId, profile)

Download Document Xml

The e-invoicing XML for a document already stored here.  Use it to get the file to send through a Peppol access point or to a German public buyer. The XML is only produced for a document that passes the &#x60;profile&#x60;&#39;s check, the one &#x60;validate_compliance&#x60; runs on the document&#39;s &#x60;data&#x60;; warnings do not block.  Returns the XML itself (&#x60;application/xml&#x60;), named after the document number and profile. A document that fails the check is a 422 &#x60;compliance_failed&#x60; producing no XML, whose &#x60;details&#x60; list every fatal violation (&#x60;rule&#x60;, &#x60;path&#x60;, &#x60;message&#x60;, &#x60;severity&#x60;, &#x60;ruleset&#x60;). Any other 422 explains a refusal: an unknown &#x60;profile&#x60;, a document type with no e-invoice form, or a document that states no &#x60;tax_scheme&#x60;.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.ComplianceApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    ComplianceApi apiInstance = new ComplianceApi(defaultClient);
    String documentId = "documentId_example"; // String | The document's `id`, as returned when it was created or listed.
    String profile = "peppol_bis_billing_3"; // String | Which ruleset to write this against. No default: a document valid under one can be rejected by another, so the choice is the request.
    try {
      String result = apiInstance.downloadDocumentXml(documentId, profile);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ComplianceApi#downloadDocumentXml");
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
| **documentId** | **String**| The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. | |
| **profile** | **String**| Which ruleset to write this against. No default: a document valid under one can be rejected by another, so the choice is the request. | |

### Return type

**String**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/xml, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The stored document as XML, in the syntax the chosen profile is expressed in — UBL for Peppol BIS, CII for Factur-X. |  -  |
| **422** | Validation Error |  -  |

<a id="renderDocumentXml"></a>
# **renderDocumentXml**
> String renderDocumentXml(documentComplianceRequest)

Render Document Xml

Produce the e-invoicing XML for a document supplied inline, without saving a document.  Use it to get the file to send through a Peppol access point or to a German public buyer. Takes the same body as &#x60;validate_compliance&#x60; and runs the same check: the XML is only produced for a document that passes it. Warnings do not block. For a document stored here, use &#x60;download_document_xml&#x60;.  The syntax follows from &#x60;profile&#x60; — UBL for Peppol BIS and &#x60;xrechnung_ubl&#x60;, CII for Factur-X and &#x60;xrechnung_cii&#x60; — so it is not a separate input.  Returns the XML itself (&#x60;application/xml&#x60;), named after the document number and profile. A document that fails the check is a 422 &#x60;compliance_failed&#x60; producing no XML, whose &#x60;details&#x60; list every fatal violation (&#x60;rule&#x60;, &#x60;path&#x60;, &#x60;message&#x60;, &#x60;severity&#x60;, &#x60;ruleset&#x60;). Any other 422 explains a refusal: an unknown &#x60;profile&#x60;, a &#x60;document_type&#x60; with no e-invoice form (invoices and credit notes have one), a document that states no &#x60;tax_scheme&#x60;, or invalid arithmetic.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.ComplianceApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    ComplianceApi apiInstance = new ComplianceApi(defaultClient);
    DocumentComplianceRequest documentComplianceRequest = new DocumentComplianceRequest(); // DocumentComplianceRequest | 
    try {
      String result = apiInstance.renderDocumentXml(documentComplianceRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ComplianceApi#renderDocumentXml");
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
| **documentComplianceRequest** | [**DocumentComplianceRequest**](DocumentComplianceRequest.md)|  | |

### Return type

**String**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/xml, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The document as XML, in the syntax the chosen profile is expressed in — UBL for Peppol BIS, CII for Factur-X. |  -  |
| **422** | Validation Error |  -  |

<a id="validateCompliance"></a>
# **validateCompliance**
> DocumentComplianceResponse validateCompliance(documentComplianceRequest)

Validate Compliance

Check a document against an e-invoicing ruleset, without rendering it or saving a document.  Use it before sending an e-invoice — Peppol, XRechnung, Factur-X — and before &#x60;render_document&#x60; with &#x60;format: facturx_pdf&#x60;, which refuses a document that fails. It costs no render and creates no document, so check every document. Like every API call, the request and response are kept in your account&#39;s API log. Takes the same body as &#x60;render_document_xml&#x60;, which produces the XML once this passes. For structure only, &#x60;validate_document&#x60; is cheaper.  Two tiers run. The mandatory-field check names a field of the request to change; Schematron then serializes the document and runs the published rules at the version in &#x60;ruleset_version&#x60; — the artefacts an access point runs — so a finding quotes the rule id a rejection notice would quote.  Returns &#x60;data&#x60;: &#x60;valid&#x60; (nothing fatal found), &#x60;fully_checked&#x60; (every ruleset ran), &#x60;rulesets&#x60; (what ran), &#x60;in_scope&#x60;, and &#x60;violations&#x60;, each with &#x60;rule&#x60;, &#x60;path&#x60;, &#x60;message&#x60;, &#x60;severity&#x60; and &#x60;ruleset&#x60;; warnings do not make a document invalid. An unknown &#x60;profile&#x60; is a 422 listing the valid ones, as is a body whose arithmetic is invalid.

### Example
```java
// Import classes:
import com.invoicepdfs.ApiClient;
import com.invoicepdfs.ApiException;
import com.invoicepdfs.Configuration;
import com.invoicepdfs.auth.*;
import com.invoicepdfs.models.*;
import org.openapitools.client.api.ComplianceApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure HTTP bearer authorization: HTTPBearer
    HttpBearerAuth HTTPBearer = (HttpBearerAuth) defaultClient.getAuthentication("HTTPBearer");
    HTTPBearer.setBearerToken("BEARER TOKEN");

    ComplianceApi apiInstance = new ComplianceApi(defaultClient);
    DocumentComplianceRequest documentComplianceRequest = new DocumentComplianceRequest(); // DocumentComplianceRequest | 
    try {
      DocumentComplianceResponse result = apiInstance.validateCompliance(documentComplianceRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ComplianceApi#validateCompliance");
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
| **documentComplianceRequest** | [**DocumentComplianceRequest**](DocumentComplianceRequest.md)|  | |

### Return type

[**DocumentComplianceResponse**](DocumentComplianceResponse.md)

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

