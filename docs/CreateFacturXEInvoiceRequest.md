# PDFGeneratorAPI::CreateFacturXEInvoiceRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **template** | [**CreateFacturXEInvoiceRequestTemplate**](CreateFacturXEInvoiceRequestTemplate.md) |  |  |
| **profile** | **String** | Factur-X conformance level. | [optional][default to &#39;basic&#39;] |
| **output** | [**OutputParam**](OutputParam.md) |  | [optional][default to &#39;base64&#39;] |
| **name** | **String** | Generated document name (optional) | [optional][default to &#39;&#39;] |
| **metadata** | [**MetadataParam**](MetadataParam.md) |  | [optional] |
| **eseal** | **Boolean** | Seals the generated PDF with a digital signature (PAdES B-T) that carries a trusted RFC 3161 timestamp and your organization&#39;s name, so anyone can verify that the document has not changed since it was generated. The seal is applied last, after Make Accessible. Available for PDF documents only, and skipped in preview mode (&#x60;testing&#x60;). When enabled, a separate Sign document action is executed, which consumes additional credits. Requires the Simple Electronic Signature feature in your pricing plan, turned on in Document settings. | [optional][default to false] |

## Example

```ruby
require 'pdf_generator_api_client'

instance = PDFGeneratorAPI::CreateFacturXEInvoiceRequest.new(
  template: null,
  profile: basic,
  output: null,
  name: Invoice 123,
  metadata: null,
  eseal: false
)
```

