# PDFGeneratorAPI::SignerParam

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id_code** | **String** | Signer&#39;s personal identification code | [optional] |
| **first_name** | **String** | Signer&#39;s first name | [optional] |
| **last_name** | **String** | Signer&#39;s last name | [optional] |
| **email** | **String** | Signer&#39;s email address | [optional] |
| **signature_id** | **String** | Name of the signature field, without periods. If the document has an empty signature field with this name, the signature fills it, and a &#x60;signature&#x60; image goes in that field&#39;s box. The image&#39;s &#x60;location&#x60; is still required, because its &#x60;page&#x60; must exist in the document and it places the image when the document has no field with this name. A field that is already signed is rejected. Left out, a unique name is generated. | [optional] |

## Example

```ruby
require 'pdf_generator_api_client'

instance = PDFGeneratorAPI::SignerParam.new(
  id_code: 38001085718,
  first_name: John,
  last_name: Doe,
  email: john.doe@example.com,
  signature_id: Signature_1
)
```

