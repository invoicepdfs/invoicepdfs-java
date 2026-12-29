

# DocumentPatchRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**number** | **String** |  |  [optional] |
|**documentType** | [**DocumentTypeEnum**](#DocumentTypeEnum) |  |  [optional] |
|**issueDate** | **LocalDate** |  |  [optional] |
|**dueDate** | **LocalDate** |  |  [optional] |
|**currency** | **String** |  |  [optional] |
|**locale** | **String** |  |  [optional] |
|**businessProfileId** | **String** |  |  [optional] |
|**customerId** | **String** |  |  [optional] |
|**sourceDocumentId** | **String** |  |  [optional] |
|**reason** | **String** |  |  [optional] |
|**shipTo** | [**PostalAddress**](PostalAddress.md) |  |  [optional] |
|**buyerReference** | **String** |  |  [optional] |
|**taxScheme** | **String** |  |  [optional] |
|**deliveryDate** | **LocalDate** |  |  [optional] |
|**lineItems** | [**List&lt;StandardLineItemInput&gt;**](StandardLineItemInput.md) |  |  [optional] |
|**discounts** | [**List&lt;LineItemDiscountInput&gt;**](LineItemDiscountInput.md) |  |  [optional] |
|**shipping** | [**InvoiceShippingInput**](InvoiceShippingInput.md) |  |  [optional] |
|**notes** | [**List&lt;InvoiceNoteInput&gt;**](InvoiceNoteInput.md) |  |  [optional] |
|**terms** | [**List&lt;InvoiceTermInput&gt;**](InvoiceTermInput.md) |  |  [optional] |
|**customFields** | [**List&lt;InvoiceCustomFieldInput&gt;**](InvoiceCustomFieldInput.md) |  |  [optional] |
|**payment** | [**InvoicePaymentInput**](InvoicePaymentInput.md) |  |  [optional] |
|**branding** | [**InvoiceBrandingInput**](InvoiceBrandingInput.md) |  |  [optional] |
|**templateId** | **String** |  |  [optional] |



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



