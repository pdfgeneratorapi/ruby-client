# PDFGeneratorAPI::MeasureTextRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **unit** | **String** | The unit of every width and height, given and returned. | [optional][default to &#39;cm&#39;] |
| **texts** | [**Array&lt;MeasureTextRequestTextsInner&gt;**](MeasureTextRequestTextsInner.md) | The texts to measure, at most 20. |  |

## Example

```ruby
require 'pdf_generator_api_client'

instance = PDFGeneratorAPI::MeasureTextRequest.new(
  unit: null,
  texts: null
)
```

