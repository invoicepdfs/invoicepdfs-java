

# DocumentRenderRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**documentType** | [**DocumentTypeEnum**](#DocumentTypeEnum) | Which kind of document: &#x60;invoice&#x60;, &#x60;credit_note&#x60;, &#x60;debit_note&#x60;, &#x60;quote&#x60;, &#x60;receipt&#x60;, &#x60;proforma&#x60;, &#x60;purchase_order&#x60; or &#x60;delivery_note&#x60;. Types differ in title and labels, not in the shape of &#x60;data&#x60;. |  [optional] |
|**schemaVersion** | [**SchemaVersionEnum**](#SchemaVersionEnum) | Accepted for compatibility and changes nothing: &#x60;1.0&#x60; is the only version. |  [optional] |
|**data** | [**DocumentInvoiceDataInput**](DocumentInvoiceDataInput.md) |  |  |
|**template** | [**DocumentTemplateRef**](DocumentTemplateRef.md) |  |  |
|**output** | [**DocumentOutputOptions**](DocumentOutputOptions.md) |  |  [optional] |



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



## Enum: SchemaVersionEnum

| Name | Value |
|---- | -----|
| _1_0 | &quot;1.0&quot; |



