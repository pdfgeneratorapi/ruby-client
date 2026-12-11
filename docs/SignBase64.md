# PDFGeneratorAPI::SignBase64

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **file_base64** | **String** | PDF document in base64 encoded string format, up to 20 MB |  |
| **name** | **String** | Name for the PDF file | [optional] |
| **output** | **String** | Returned document output format | [optional][default to &#39;base64&#39;] |
| **signer** | [**SignerParam**](SignerParam.md) |  | [optional] |
| **signature** | [**SignatureParam**](SignatureParam.md) |  | [optional] |

## Example

```ruby
require 'pdf_generator_api_client'

instance = PDFGeneratorAPI::SignBase64.new(
  file_base64: null,
  name: null,
  output: null,
  signer: null,
  signature: null
)
```

