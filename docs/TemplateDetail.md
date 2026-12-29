

# TemplateDetail


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**templateId** | **String** |  |  |
|**name** | **String** |  |  |
|**description** | **String** | What the design looks like, in one line. |  |
|**category** | [**CategoryEnum**](#CategoryEnum) | &#x60;basic&#x60; is plain on white paper; &#x60;colorful&#x60; has tinted paper or filled areas. |  |
|**colors** | [**List&lt;ColorsEnum&gt;**](#List&lt;ColorsEnum&gt;) | The colours it shows, the main one first. |  |
|**tags** | **List&lt;String&gt;** | Its typeface and layout, such as &#x60;serif&#x60;, &#x60;striped rows&#x60; or &#x60;side column&#x60;. |  |
|**previewUrl** | **String** | A picture of a sample invoice in this design (WebP, 1000 pixels wide). Public. |  |
|**thumbnailUrl** | **String** | The same picture, 400 pixels wide. Public. |  |
|**documentType** | [**DocumentTypeEnum**](#DocumentTypeEnum) |  |  [optional] |
|**engine** | **String** |  |  [optional] |
|**config** | [**TemplateConfig**](TemplateConfig.md) |  |  |



## Enum: CategoryEnum

| Name | Value |
|---- | -----|
| BASIC | &quot;basic&quot; |
| COLORFUL | &quot;colorful&quot; |



## Enum: List&lt;ColorsEnum&gt;

| Name | Value |
|---- | -----|
| BLACK | &quot;black&quot; |
| GREY | &quot;grey&quot; |
| BROWN | &quot;brown&quot; |
| BLUE | &quot;blue&quot; |
| TEAL | &quot;teal&quot; |
| GREEN | &quot;green&quot; |
| RED | &quot;red&quot; |
| ORANGE | &quot;orange&quot; |
| PURPLE | &quot;purple&quot; |
| YELLOW | &quot;yellow&quot; |
| PINK | &quot;pink&quot; |



## Enum: DocumentTypeEnum

| Name | Value |
|---- | -----|
| INVOICE | &quot;invoice&quot; |



