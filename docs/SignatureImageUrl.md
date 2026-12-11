# PDFGeneratorAPI::SignatureImageUrl

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **image_url** | **String** | Public HTTPS URL to a PNG image, up to 2 MB |  |
| **location** | [**SignatureLocationParam**](SignatureLocationParam.md) |  |  |

## Example

```ruby
require 'pdf_generator_api_client'

instance = PDFGeneratorAPI::SignatureImageUrl.new(
  image_url: https://example.com/signature.png,
  location: null
)
```

