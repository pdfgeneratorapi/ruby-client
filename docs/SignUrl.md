# PDFGeneratorAPI::SignUrl

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **file_url** | **String** | Public HTTPS URL to a PDF document, up to 20 MB |  |
| **name** | **String** | Name for the PDF file | [optional] |
| **output** | **String** | Returned document output format | [optional][default to &#39;base64&#39;] |
| **signer** | [**SignerParam**](SignerParam.md) |  | [optional] |
| **signature** | [**SignatureParam**](SignatureParam.md) |  | [optional] |

## Example

```ruby
require 'pdf_generator_api_client'

instance = PDFGeneratorAPI::SignUrl.new(
  file_url: https://example.com/document.pdf,
  name: null,
  output: null,
  signer: null,
  signature: null
)
```

