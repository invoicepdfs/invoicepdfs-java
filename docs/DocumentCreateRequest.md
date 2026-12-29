

# DocumentCreateRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**documentType** | [**DocumentTypeEnum**](#DocumentTypeEnum) | Which kind of document: &#x60;invoice&#x60;, &#x60;credit_note&#x60;, &#x60;debit_note&#x60;, &#x60;quote&#x60;, &#x60;receipt&#x60;, &#x60;proforma&#x60;, &#x60;purchase_order&#x60; or &#x60;delivery_note&#x60;. Types differ in title, numbering and lifecycle, not in the shape of the data. |  [optional] |
|**number** | **String** |  |  [optional] |
|**issueDate** | **LocalDate** | The date the document is issued, &#x60;YYYY-MM-DD&#x60;. |  |
|**dueDate** | **LocalDate** |  |  [optional] |
|**currency** | **String** | Three-letter ISO 4217 code, such as &#x60;USD&#x60; or &#x60;EUR&#x60;. Every amount on the document is in this currency. |  |
|**locale** | **String** |  |  [optional] |
|**businessProfileId** | **String** | The &#x60;id&#x60; of the business profile to issue as (starts &#x60;biz_&#x60;): the seller printed on the document, or the buyer on a &#x60;purchase_order&#x60;, which you send to a supplier. An id not on your account is refused with 404. |  |
|**customerId** | **String** | The &#x60;id&#x60; of the stored customer the document is addressed to (starts &#x60;cus_&#x60;): the buyer printed on the document, with their billing address, or the supplier on a &#x60;purchase_order&#x60;. An id not on your account is refused with 404. |  |
|**sourceDocumentId** | **String** |  |  [optional] |
|**reason** | **String** |  |  [optional] |
|**shipTo** | [**PostalAddress**](PostalAddress.md) |  |  [optional] |
|**buyerReference** | **String** |  |  [optional] |
|**taxScheme** | **String** |  |  [optional] |
|**deliveryDate** | **LocalDate** |  |  [optional] |
|**lineItems** | [**List&lt;StandardLineItemInput&gt;**](StandardLineItemInput.md) | What is being billed, one entry per line: &#x60;name&#x60;, &#x60;quantity&#x60; and &#x60;unit_price&#x60; as decimal strings, with optional per-line taxes and discounts. Send prices only — every total is computed from these. |  |
|**discounts** | [**List&lt;LineItemDiscountInput&gt;**](LineItemDiscountInput.md) | Discounts on the whole document, each &#x60;percentage&#x60; or a &#x60;fixed&#x60; amount. They reduce the taxable value, spread across the lines in proportion, before tax. A discount on one line goes on that line item instead. |  [optional] |
|**shipping** | [**InvoiceShippingInput**](InvoiceShippingInput.md) |  |  [optional] |
|**notes** | [**List&lt;InvoiceNoteInput&gt;**](InvoiceNoteInput.md) | Free-text notes printed on the document, such as a thank-you. |  [optional] |
|**terms** | [**List&lt;InvoiceTermInput&gt;**](InvoiceTermInput.md) | Terms printed on the document, such as payment terms. |  [optional] |
|**customFields** | [**List&lt;InvoiceCustomFieldInput&gt;**](InvoiceCustomFieldInput.md) | Extra labelled values printed on the document, such as a PO number. |  [optional] |
|**payment** | [**InvoicePaymentInput**](InvoicePaymentInput.md) |  |  [optional] |
|**branding** | [**InvoiceBrandingInput**](InvoiceBrandingInput.md) |  |  [optional] |
|**brandingProfileId** | **String** |  |  [optional] |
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



