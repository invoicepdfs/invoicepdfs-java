

# DocumentOut


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** |  |  |
|**documentType** | [**DocumentTypeEnum**](#DocumentTypeEnum) |  |  |
|**number** | **String** |  |  |
|**status** | **DocumentStatus** |  |  |
|**issueDate** | **LocalDate** |  |  |
|**dueDate** | **LocalDate** |  |  [optional] |
|**currency** | **String** |  |  |
|**locale** | **String** |  |  [optional] |
|**businessProfileId** | **String** |  |  |
|**customerId** | **String** |  |  |
|**sourceDocumentId** | **String** |  |  [optional] |
|**reason** | **String** |  |  [optional] |
|**templateId** | **String** | The design it prints with. |  |
|**templateVersion** | **Integer** |  |  [optional] |
|**data** | **Map&lt;String, Object&gt;** | The document&#39;s content, in the shape &#x60;data&#x60; takes on the stateless endpoints such as &#x60;POST /documents/calculate&#x60; and &#x60;POST /documents/validate-compliance&#x60;, so it can be sent to them as is. Its state is on the document itself: &#x60;status&#x60;, &#x60;locale&#x60;, &#x60;source_document_id&#x60;. |  |
|**totals** | [**InvoiceTotalsOut**](InvoiceTotalsOut.md) |  |  |
|**createdAt** | **String** |  |  |
|**updatedAt** | **String** |  |  |
|**finalizedAt** | **String** |  |  [optional] |



## Enum: DocumentTypeEnum

| Name | Value |
|---- | -----|
| INVOICE | &quot;invoice&quot; |
| CREDIT_NOTE | &quot;credit_note&quot; |
| DEBIT_NOTE | &quot;debit_note&quot; |
| QUOTE | &quot;quote&quot; |
| RECEIPT | &quot;receipt&quot; |
| PROFORMA | &quot;proforma&quot; |
| PURCHASE_ORDER | &quot;purchase_order&quot; |
| DELIVERY_NOTE | &quot;delivery_note&quot; |



