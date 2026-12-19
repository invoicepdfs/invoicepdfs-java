

# BatchOutputOptions


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**format** | [**FormatEnum**](#FormatEnum) |  |  [optional] |
|**combine** | **Boolean** | Must be false: combining the PDFs into one file is not supported, and true is refused with 422. Each item is its own PDF in the batch&#39;s ZIP. |  [optional] |
|**archiveFormat** | [**ArchiveFormatEnum**](#ArchiveFormatEnum) |  |  [optional] |



## Enum: FormatEnum

| Name | Value |
|---- | -----|
| PDF | &quot;pdf&quot; |



## Enum: ArchiveFormatEnum

| Name | Value |
|---- | -----|
| ZIP | &quot;zip&quot; |



