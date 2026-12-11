# PDFGeneratorAPI::SignatureImageBase64

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **image_base64** | **String** | PNG image in base64 encoded string format, up to 2 MB |  |
| **location** | [**SignatureLocationParam**](SignatureLocationParam.md) |  |  |

## Example

```ruby
require 'pdf_generator_api_client'

instance = PDFGeneratorAPI::SignatureImageBase64.new(
  image_base64: null,
  location: null
)
```

