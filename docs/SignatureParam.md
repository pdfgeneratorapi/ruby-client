# PDFGeneratorAPI::SignatureParam

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **image_url** | **String** | Public HTTPS URL to a PNG image, up to 2 MB |  |
| **location** | [**SignatureLocationParam**](SignatureLocationParam.md) |  |  |
| **image_base64** | **String** | PNG image in base64 encoded string format, up to 2 MB |  |

## Example

```ruby
require 'pdf_generator_api_client'

instance = PDFGeneratorAPI::SignatureParam.new(
  image_url: https://example.com/signature.png,
  location: null,
  image_base64: null
)
```

