

# RecurringInvoicePatchRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**frequency** | **String** | How often an invoice is issued: &#x60;daily&#x60;, &#x60;weekly&#x60;, &#x60;monthly&#x60;, &#x60;quarterly&#x60; or &#x60;yearly&#x60;. The occurrence already scheduled is not moved; the new rhythm counts from it. |  [optional] |
|**interval** | **Integer** | Issue every N periods of the frequency: 2 with &#x60;monthly&#x60; is every other month. Counts from the occurrence already scheduled, which is not moved. |  [optional] |
|**endDate** | **LocalDate** |  |  [optional] |
|**maxOccurrences** | **Integer** |  |  [optional] |
|**numberingSequenceId** | **String** |  |  [optional] |
|**autoFinalize** | **Boolean** | true creates each generated invoice as &#x60;finalized&#x60; rather than &#x60;draft&#x60;. Nothing is emailed either way. |  [optional] |
|**invoiceTemplate** | [**InvoiceDraftRequest**](InvoiceDraftRequest.md) |  |  [optional] |



