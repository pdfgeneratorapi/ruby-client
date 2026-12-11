# PDFGeneratorAPI::SignatureLocationParam

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **page** | **Integer** | Page number, starting from 1 |  |
| **left** | **Float** | Distance from the left edge of the page to the left edge of the image, in &#x60;unit&#x60; |  |
| **bottom** | **Float** | Distance from the bottom edge of the page to the bottom edge of the image, in &#x60;unit&#x60; |  |
| **width** | **Float** | Width of the image box, in &#x60;unit&#x60;. Left out, it follows &#x60;height&#x60; and the image&#39;s proportions; with both left out, the image is shown at 96 DPI. | [optional] |
| **height** | **Float** | Height of the image box, in &#x60;unit&#x60;. Left out, it follows &#x60;width&#x60; and the image&#39;s proportions. With both set, the image is fitted inside the box without distortion and centered. | [optional] |
| **unit** | **String** | Unit of &#x60;left&#x60;, &#x60;bottom&#x60;, &#x60;width&#x60; and &#x60;height&#x60; | [optional][default to &#39;cm&#39;] |

## Example

```ruby
require 'pdf_generator_api_client'

instance = PDFGeneratorAPI::SignatureLocationParam.new(
  page: 1,
  left: 2.5,
  bottom: 3,
  width: 5,
  height: 2,
  unit: null
)
```

