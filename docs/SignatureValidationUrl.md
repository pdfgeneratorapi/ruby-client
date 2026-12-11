# PDFGeneratorAPI::SignatureValidationUrl

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **file_url** | **String** | Public HTTPS URL to a PDF document, up to 20 MB |  |

## Example

```ruby
require 'pdf_generator_api_client'

instance = PDFGeneratorAPI::SignatureValidationUrl.new(
  file_url: https://example.com/document.pdf
)
```

