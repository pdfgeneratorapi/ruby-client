# PDFGeneratorAPI::SignDocumentRequest

## Class instance methods

### `openapi_one_of`

Returns the list of classes defined in oneOf.

#### Example

```ruby
require 'pdf_generator_api_client'

PDFGeneratorAPI::SignDocumentRequest.openapi_one_of
# =>
# [
#   :'SignBase64',
#   :'SignUrl'
# ]
```

### build

Find the appropriate object from the `openapi_one_of` list and casts the data into it.

#### Example

```ruby
require 'pdf_generator_api_client'

PDFGeneratorAPI::SignDocumentRequest.build(data)
# => #<SignBase64:0x00007fdd4aab02a0>

PDFGeneratorAPI::SignDocumentRequest.build(data_that_doesnt_match)
# => nil
```

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| **data** | **Mixed** | data to be matched against the list of oneOf items |

#### Return type

- `SignBase64`
- `SignUrl`
- `nil` (if no type matches)

