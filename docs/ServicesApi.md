# PDFGeneratorAPI::ServicesApi

All URIs are relative to *https://us1.pdfgeneratorapi.com/api/v4*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**add_watermark**](ServicesApi.md#add_watermark) | **POST** /pdfservices/watermark | Add watermark |
| [**decrypt_document**](ServicesApi.md#decrypt_document) | **POST** /pdfservices/decrypt | Decrypt document |
| [**encrypt_document**](ServicesApi.md#encrypt_document) | **POST** /pdfservices/encrypt | Encrypt document |
| [**extract_form_fields**](ServicesApi.md#extract_form_fields) | **POST** /pdfservices/form/fields | Extract form fields |
| [**fill_form_fields**](ServicesApi.md#fill_form_fields) | **POST** /pdfservices/form/fill | Fill form fields |
| [**make_accessible**](ServicesApi.md#make_accessible) | **POST** /pdfservices/make-accessible | Make accessible |
| [**optimize_document**](ServicesApi.md#optimize_document) | **POST** /pdfservices/optimize | Optimize document |
| [**sign_document**](ServicesApi.md#sign_document) | **POST** /pdfservices/sign | Sign document |
| [**validate_pdf_signatures**](ServicesApi.md#validate_pdf_signatures) | **POST** /pdfservices/signatures | Validate PDF signatures |


## add_watermark

> <InlineObject8> add_watermark(add_watermark_request)

Add watermark

Adds a text or an image watermark to PDF document from base64 string or a remote URL.

### Examples

```ruby
require 'time'
require 'pdf_generator_api_client'
# setup authorization
PDFGeneratorAPI.configure do |config|
  # Configure Bearer authorization (JWT): JSONWebTokenAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PDFGeneratorAPI::ServicesApi.new
add_watermark_request = PDFGeneratorAPI::WatermarkBase64.new({file_base64: 'file_base64_example', watermark: PDFGeneratorAPI::WatermarkFileUrlWatermark.new}) # AddWatermarkRequest | 

begin
  # Add watermark
  result = api_instance.add_watermark(add_watermark_request)
  p result
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling ServicesApi->add_watermark: #{e}"
end
```

#### Using the add_watermark_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InlineObject8>, Integer, Hash)> add_watermark_with_http_info(add_watermark_request)

```ruby
begin
  # Add watermark
  data, status_code, headers = api_instance.add_watermark_with_http_info(add_watermark_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InlineObject8>
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling ServicesApi->add_watermark_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **add_watermark_request** | [**AddWatermarkRequest**](AddWatermarkRequest.md) |  |  |

### Return type

[**InlineObject8**](InlineObject8.md)

### Authorization

[JSONWebTokenAuth](../README.md#JSONWebTokenAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## decrypt_document

> <InlineObject8> decrypt_document(encrypt_document_request)

Decrypt document

Decrypts an encrypted PDF document from base64 string or a remote URL.

### Examples

```ruby
require 'time'
require 'pdf_generator_api_client'
# setup authorization
PDFGeneratorAPI.configure do |config|
  # Configure Bearer authorization (JWT): JSONWebTokenAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PDFGeneratorAPI::ServicesApi.new
encrypt_document_request = PDFGeneratorAPI::EncryptAndDecryptBase64.new({file_base64: 'file_base64_example', owner_password: 'owner_password_example'}) # EncryptDocumentRequest | 

begin
  # Decrypt document
  result = api_instance.decrypt_document(encrypt_document_request)
  p result
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling ServicesApi->decrypt_document: #{e}"
end
```

#### Using the decrypt_document_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InlineObject8>, Integer, Hash)> decrypt_document_with_http_info(encrypt_document_request)

```ruby
begin
  # Decrypt document
  data, status_code, headers = api_instance.decrypt_document_with_http_info(encrypt_document_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InlineObject8>
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling ServicesApi->decrypt_document_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **encrypt_document_request** | [**EncryptDocumentRequest**](EncryptDocumentRequest.md) |  |  |

### Return type

[**InlineObject8**](InlineObject8.md)

### Authorization

[JSONWebTokenAuth](../README.md#JSONWebTokenAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## encrypt_document

> <InlineObject8> encrypt_document(encrypt_document_request)

Encrypt document

Encrypts a PDF document from base64 string or a remote URL.

### Examples

```ruby
require 'time'
require 'pdf_generator_api_client'
# setup authorization
PDFGeneratorAPI.configure do |config|
  # Configure Bearer authorization (JWT): JSONWebTokenAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PDFGeneratorAPI::ServicesApi.new
encrypt_document_request = PDFGeneratorAPI::EncryptAndDecryptBase64.new({file_base64: 'file_base64_example', owner_password: 'owner_password_example'}) # EncryptDocumentRequest | 

begin
  # Encrypt document
  result = api_instance.encrypt_document(encrypt_document_request)
  p result
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling ServicesApi->encrypt_document: #{e}"
end
```

#### Using the encrypt_document_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InlineObject8>, Integer, Hash)> encrypt_document_with_http_info(encrypt_document_request)

```ruby
begin
  # Encrypt document
  data, status_code, headers = api_instance.encrypt_document_with_http_info(encrypt_document_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InlineObject8>
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling ServicesApi->encrypt_document_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **encrypt_document_request** | [**EncryptDocumentRequest**](EncryptDocumentRequest.md) |  |  |

### Return type

[**InlineObject8**](InlineObject8.md)

### Authorization

[JSONWebTokenAuth](../README.md#JSONWebTokenAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## extract_form_fields

> <InlineObject13> extract_form_fields(extract_form_fields_request)

Extract form fields

Extracts form fields and their metadata from a PDF document using base64 string or a remote URL.

### Examples

```ruby
require 'time'
require 'pdf_generator_api_client'
# setup authorization
PDFGeneratorAPI.configure do |config|
  # Configure Bearer authorization (JWT): JSONWebTokenAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PDFGeneratorAPI::ServicesApi.new
extract_form_fields_request = PDFGeneratorAPI::FormFieldsBase64.new({file_base64: 'file_base64_example'}) # ExtractFormFieldsRequest | 

begin
  # Extract form fields
  result = api_instance.extract_form_fields(extract_form_fields_request)
  p result
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling ServicesApi->extract_form_fields: #{e}"
end
```

#### Using the extract_form_fields_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InlineObject13>, Integer, Hash)> extract_form_fields_with_http_info(extract_form_fields_request)

```ruby
begin
  # Extract form fields
  data, status_code, headers = api_instance.extract_form_fields_with_http_info(extract_form_fields_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InlineObject13>
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling ServicesApi->extract_form_fields_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **extract_form_fields_request** | [**ExtractFormFieldsRequest**](ExtractFormFieldsRequest.md) |  |  |

### Return type

[**InlineObject13**](InlineObject13.md)

### Authorization

[JSONWebTokenAuth](../README.md#JSONWebTokenAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## fill_form_fields

> <InlineObject8> fill_form_fields(fill_form_fields_request)

Fill form fields

Fills form fields in a PDF document with provided data from base64 string or a remote URL.

### Examples

```ruby
require 'time'
require 'pdf_generator_api_client'
# setup authorization
PDFGeneratorAPI.configure do |config|
  # Configure Bearer authorization (JWT): JSONWebTokenAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PDFGeneratorAPI::ServicesApi.new
fill_form_fields_request = PDFGeneratorAPI::FormFillBase64.new({file_base64: 'file_base64_example', data: {"firstName":"John","lastName":"Doe","email":"john.doe@example.com"}}) # FillFormFieldsRequest | 

begin
  # Fill form fields
  result = api_instance.fill_form_fields(fill_form_fields_request)
  p result
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling ServicesApi->fill_form_fields: #{e}"
end
```

#### Using the fill_form_fields_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InlineObject8>, Integer, Hash)> fill_form_fields_with_http_info(fill_form_fields_request)

```ruby
begin
  # Fill form fields
  data, status_code, headers = api_instance.fill_form_fields_with_http_info(fill_form_fields_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InlineObject8>
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling ServicesApi->fill_form_fields_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **fill_form_fields_request** | [**FillFormFieldsRequest**](FillFormFieldsRequest.md) |  |  |

### Return type

[**InlineObject8**](InlineObject8.md)

### Authorization

[JSONWebTokenAuth](../README.md#JSONWebTokenAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## make_accessible

> <InlineObject8> make_accessible(make_accessible_request)

Make accessible

Tags a PDF document for accessibility from base64 string or a remote URL.

### Examples

```ruby
require 'time'
require 'pdf_generator_api_client'
# setup authorization
PDFGeneratorAPI.configure do |config|
  # Configure Bearer authorization (JWT): JSONWebTokenAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PDFGeneratorAPI::ServicesApi.new
make_accessible_request = PDFGeneratorAPI::MakeAccessibleBase64.new({file_base64: 'file_base64_example'}) # MakeAccessibleRequest | 

begin
  # Make accessible
  result = api_instance.make_accessible(make_accessible_request)
  p result
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling ServicesApi->make_accessible: #{e}"
end
```

#### Using the make_accessible_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InlineObject8>, Integer, Hash)> make_accessible_with_http_info(make_accessible_request)

```ruby
begin
  # Make accessible
  data, status_code, headers = api_instance.make_accessible_with_http_info(make_accessible_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InlineObject8>
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling ServicesApi->make_accessible_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **make_accessible_request** | [**MakeAccessibleRequest**](MakeAccessibleRequest.md) |  |  |

### Return type

[**InlineObject8**](InlineObject8.md)

### Authorization

[JSONWebTokenAuth](../README.md#JSONWebTokenAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## optimize_document

> <InlineObject11> optimize_document(optimize_document_request)

Optimize document

Optimizes the size of a PDF document from base64 string or a remote URL.

### Examples

```ruby
require 'time'
require 'pdf_generator_api_client'
# setup authorization
PDFGeneratorAPI.configure do |config|
  # Configure Bearer authorization (JWT): JSONWebTokenAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PDFGeneratorAPI::ServicesApi.new
optimize_document_request = PDFGeneratorAPI::OptimizeBase64.new({file_base64: 'file_base64_example'}) # OptimizeDocumentRequest | 

begin
  # Optimize document
  result = api_instance.optimize_document(optimize_document_request)
  p result
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling ServicesApi->optimize_document: #{e}"
end
```

#### Using the optimize_document_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InlineObject11>, Integer, Hash)> optimize_document_with_http_info(optimize_document_request)

```ruby
begin
  # Optimize document
  data, status_code, headers = api_instance.optimize_document_with_http_info(optimize_document_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InlineObject11>
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling ServicesApi->optimize_document_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **optimize_document_request** | [**OptimizeDocumentRequest**](OptimizeDocumentRequest.md) |  |  |

### Return type

[**InlineObject11**](InlineObject11.md)

### Authorization

[JSONWebTokenAuth](../README.md#JSONWebTokenAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## sign_document

> <InlineObject8> sign_document(sign_document_request)

Sign document

Seals a PDF document from base64 string or a remote URL with a digital signature (PAdES B-T) that carries a trusted RFC 3161 timestamp. This is the same seal the Document Viewer adds when a document is signed with Simple Electronic Signature. The signer's details are recorded in the signature itself.  The seal is invisible unless you send `signature`: a PNG image and a location on the page. The image then becomes the visible appearance of the signature, scaled to fit the box without distortion.  Requires the Simple Electronic Signature feature in your pricing plan, turned on in Document settings. 

### Examples

```ruby
require 'time'
require 'pdf_generator_api_client'
# setup authorization
PDFGeneratorAPI.configure do |config|
  # Configure Bearer authorization (JWT): JSONWebTokenAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PDFGeneratorAPI::ServicesApi.new
sign_document_request = PDFGeneratorAPI::SignBase64.new({file_base64: 'file_base64_example'}) # SignDocumentRequest | 

begin
  # Sign document
  result = api_instance.sign_document(sign_document_request)
  p result
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling ServicesApi->sign_document: #{e}"
end
```

#### Using the sign_document_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InlineObject8>, Integer, Hash)> sign_document_with_http_info(sign_document_request)

```ruby
begin
  # Sign document
  data, status_code, headers = api_instance.sign_document_with_http_info(sign_document_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InlineObject8>
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling ServicesApi->sign_document_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **sign_document_request** | [**SignDocumentRequest**](SignDocumentRequest.md) |  |  |

### Return type

[**InlineObject8**](InlineObject8.md)

### Authorization

[JSONWebTokenAuth](../README.md#JSONWebTokenAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## validate_pdf_signatures

> <InlineObject16> validate_pdf_signatures(validate_pdf_signatures_request)

Validate PDF signatures

Reports on every digital signature a PDF document from a base64 string or a remote URL carries: who signed, when a timestamp authority attested it, whether the signed bytes are unchanged and whether the certificate chains to a trusted root. The report is the same one [Validate document signatures](#tag/Documents/operation/getDocumentSignatures) returns for a stored document.  Facts are reported separately from the verdict, because a reader and a validation library can disagree in both directions. `status` reduces them to one answer, worst case first.  Each request consumes one credit. A request that reports `unavailable` — signature validation not being enabled on the deployment — validates nothing and is not charged. 

### Examples

```ruby
require 'time'
require 'pdf_generator_api_client'
# setup authorization
PDFGeneratorAPI.configure do |config|
  # Configure Bearer authorization (JWT): JSONWebTokenAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PDFGeneratorAPI::ServicesApi.new
validate_pdf_signatures_request = PDFGeneratorAPI::SignatureValidationBase64.new({file_base64: 'file_base64_example'}) # ValidatePdfSignaturesRequest | 

begin
  # Validate PDF signatures
  result = api_instance.validate_pdf_signatures(validate_pdf_signatures_request)
  p result
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling ServicesApi->validate_pdf_signatures: #{e}"
end
```

#### Using the validate_pdf_signatures_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InlineObject16>, Integer, Hash)> validate_pdf_signatures_with_http_info(validate_pdf_signatures_request)

```ruby
begin
  # Validate PDF signatures
  data, status_code, headers = api_instance.validate_pdf_signatures_with_http_info(validate_pdf_signatures_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InlineObject16>
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling ServicesApi->validate_pdf_signatures_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **validate_pdf_signatures_request** | [**ValidatePdfSignaturesRequest**](ValidatePdfSignaturesRequest.md) |  |  |

### Return type

[**InlineObject16**](InlineObject16.md)

### Authorization

[JSONWebTokenAuth](../README.md#JSONWebTokenAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

