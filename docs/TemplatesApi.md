# PDFGeneratorAPI::TemplatesApi

All URIs are relative to *https://us1.pdfgeneratorapi.com/api/v4*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**copy_template**](TemplatesApi.md#copy_template) | **POST** /templates/{templateId}/copy | Copy template |
| [**create_template**](TemplatesApi.md#create_template) | **POST** /templates | Create template |
| [**delete_template**](TemplatesApi.md#delete_template) | **DELETE** /templates/{templateId} | Delete template |
| [**get_template**](TemplatesApi.md#get_template) | **GET** /templates/{templateId} | Get template |
| [**get_template_data**](TemplatesApi.md#get_template_data) | **GET** /templates/{templateId}/data | Get template data fields |
| [**get_template_schema**](TemplatesApi.md#get_template_schema) | **GET** /templates/schema | Get schema |
| [**get_templates**](TemplatesApi.md#get_templates) | **GET** /templates | Get templates |
| [**import_template**](TemplatesApi.md#import_template) | **POST** /templates/import | Import template |
| [**measure_text**](TemplatesApi.md#measure_text) | **POST** /templates/measure-text | Measure text |
| [**open_editor**](TemplatesApi.md#open_editor) | **POST** /templates/{templateId}/editor | Open editor |
| [**update_template**](TemplatesApi.md#update_template) | **PUT** /templates/{templateId} | Update template |
| [**validate_template**](TemplatesApi.md#validate_template) | **POST** /templates/validate | Validate template |


## copy_template

> <InlineObject18> copy_template(template_id, opts)

Copy template

Creates a copy of a template to the workspace specified in authentication parameters.

### Examples

```ruby
require 'time'
require 'pdf_generator_api_client'
# setup authorization
PDFGeneratorAPI.configure do |config|
  # Configure Bearer authorization (JWT): JSONWebTokenAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PDFGeneratorAPI::TemplatesApi.new
template_id = 19375 # Integer | Template unique identifier
opts = {
  copy_template_request: PDFGeneratorAPI::CopyTemplateRequest.new # CopyTemplateRequest | 
}

begin
  # Copy template
  result = api_instance.copy_template(template_id, opts)
  p result
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling TemplatesApi->copy_template: #{e}"
end
```

#### Using the copy_template_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InlineObject18>, Integer, Hash)> copy_template_with_http_info(template_id, opts)

```ruby
begin
  # Copy template
  data, status_code, headers = api_instance.copy_template_with_http_info(template_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InlineObject18>
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling TemplatesApi->copy_template_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **template_id** | **Integer** | Template unique identifier |  |
| **copy_template_request** | [**CopyTemplateRequest**](CopyTemplateRequest.md) |  | [optional] |

### Return type

[**InlineObject18**](InlineObject18.md)

### Authorization

[JSONWebTokenAuth](../README.md#JSONWebTokenAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_template

> <InlineObject18> create_template(template_definition_new)

Create template

Creates a new template. If template configuration is not specified in the request body then an empty template is created. Template is placed to the workspace specified in authentication params. Template configuration must be sent in the request body.

### Examples

```ruby
require 'time'
require 'pdf_generator_api_client'
# setup authorization
PDFGeneratorAPI.configure do |config|
  # Configure Bearer authorization (JWT): JSONWebTokenAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PDFGeneratorAPI::TemplatesApi.new
template_definition_new = PDFGeneratorAPI::TemplateDefinitionNew.new({name: 'Invoice template'}) # TemplateDefinitionNew | Template configuration

begin
  # Create template
  result = api_instance.create_template(template_definition_new)
  p result
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling TemplatesApi->create_template: #{e}"
end
```

#### Using the create_template_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InlineObject18>, Integer, Hash)> create_template_with_http_info(template_definition_new)

```ruby
begin
  # Create template
  data, status_code, headers = api_instance.create_template_with_http_info(template_definition_new)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InlineObject18>
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling TemplatesApi->create_template_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **template_definition_new** | [**TemplateDefinitionNew**](TemplateDefinitionNew.md) | Template configuration |  |

### Return type

[**InlineObject18**](InlineObject18.md)

### Authorization

[JSONWebTokenAuth](../README.md#JSONWebTokenAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## delete_template

> delete_template(template_id)

Delete template

Deletes the template from workspace

### Examples

```ruby
require 'time'
require 'pdf_generator_api_client'
# setup authorization
PDFGeneratorAPI.configure do |config|
  # Configure Bearer authorization (JWT): JSONWebTokenAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PDFGeneratorAPI::TemplatesApi.new
template_id = 19375 # Integer | Template unique identifier

begin
  # Delete template
  api_instance.delete_template(template_id)
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling TemplatesApi->delete_template: #{e}"
end
```

#### Using the delete_template_with_http_info variant

This returns an Array which contains the response data (`nil` in this case), status code and headers.

> <Array(nil, Integer, Hash)> delete_template_with_http_info(template_id)

```ruby
begin
  # Delete template
  data, status_code, headers = api_instance.delete_template_with_http_info(template_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => nil
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling TemplatesApi->delete_template_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **template_id** | **Integer** | Template unique identifier |  |

### Return type

nil (empty response body)

### Authorization

[JSONWebTokenAuth](../README.md#JSONWebTokenAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_template

> <InlineObject18> get_template(template_id, opts)

Get template

Returns template configuration

### Examples

```ruby
require 'time'
require 'pdf_generator_api_client'
# setup authorization
PDFGeneratorAPI.configure do |config|
  # Configure Bearer authorization (JWT): JSONWebTokenAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PDFGeneratorAPI::TemplatesApi.new
template_id = 19375 # Integer | Template unique identifier
opts = {
  images: 'include' # String | `omit` replaces every file embedded in the definition with a short marker naming its type and size, such as `[omitted: image/png, 48 KB]`: an image given as a data URI (a component's `value`, a page's `backgroundImage`, an entry of `resources`) and the `backgroundPdf`. The rest of the definition is unchanged. A definition that still carries a marker cannot be saved: read the template with its images to change it, or change it with the template builder. `include`, the default, returns the definition whole. 
}

begin
  # Get template
  result = api_instance.get_template(template_id, opts)
  p result
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling TemplatesApi->get_template: #{e}"
end
```

#### Using the get_template_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InlineObject18>, Integer, Hash)> get_template_with_http_info(template_id, opts)

```ruby
begin
  # Get template
  data, status_code, headers = api_instance.get_template_with_http_info(template_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InlineObject18>
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling TemplatesApi->get_template_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **template_id** | **Integer** | Template unique identifier |  |
| **images** | **String** | &#x60;omit&#x60; replaces every file embedded in the definition with a short marker naming its type and size, such as &#x60;[omitted: image/png, 48 KB]&#x60;: an image given as a data URI (a component&#39;s &#x60;value&#x60;, a page&#39;s &#x60;backgroundImage&#x60;, an entry of &#x60;resources&#x60;) and the &#x60;backgroundPdf&#x60;. The rest of the definition is unchanged. A definition that still carries a marker cannot be saved: read the template with its images to change it, or change it with the template builder. &#x60;include&#x60;, the default, returns the definition whole.  | [optional][default to &#39;include&#39;] |

### Return type

[**InlineObject18**](InlineObject18.md)

### Authorization

[JSONWebTokenAuth](../README.md#JSONWebTokenAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_template_data

> <InlineObject2> get_template_data(template_id)

Get template data fields

Returns all data fields used in the template. Returns structured JSON data that can be used to check which data fields are used in template or autogenerate sample data. 

### Examples

```ruby
require 'time'
require 'pdf_generator_api_client'
# setup authorization
PDFGeneratorAPI.configure do |config|
  # Configure Bearer authorization (JWT): JSONWebTokenAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PDFGeneratorAPI::TemplatesApi.new
template_id = 19375 # Integer | Template unique identifier

begin
  # Get template data fields
  result = api_instance.get_template_data(template_id)
  p result
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling TemplatesApi->get_template_data: #{e}"
end
```

#### Using the get_template_data_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InlineObject2>, Integer, Hash)> get_template_data_with_http_info(template_id)

```ruby
begin
  # Get template data fields
  data, status_code, headers = api_instance.get_template_data_with_http_info(template_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InlineObject2>
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling TemplatesApi->get_template_data_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **template_id** | **Integer** | Template unique identifier |  |

### Return type

[**InlineObject2**](InlineObject2.md)

### Authorization

[JSONWebTokenAuth](../README.md#JSONWebTokenAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_template_schema

> <GetTemplateSchema200Response> get_template_schema

Get schema

Returns Template JSON Schema which defines the structure of the Template Definition.

### Examples

```ruby
require 'time'
require 'pdf_generator_api_client'

api_instance = PDFGeneratorAPI::TemplatesApi.new

begin
  # Get schema
  result = api_instance.get_template_schema
  p result
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling TemplatesApi->get_template_schema: #{e}"
end
```

#### Using the get_template_schema_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetTemplateSchema200Response>, Integer, Hash)> get_template_schema_with_http_info

```ruby
begin
  # Get schema
  data, status_code, headers = api_instance.get_template_schema_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetTemplateSchema200Response>
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling TemplatesApi->get_template_schema_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**GetTemplateSchema200Response**](GetTemplateSchema200Response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_templates

> <InlineObject4> get_templates(opts)

Get templates

Returns a list of templates available for the authenticated workspace

### Examples

```ruby
require 'time'
require 'pdf_generator_api_client'
# setup authorization
PDFGeneratorAPI.configure do |config|
  # Configure Bearer authorization (JWT): JSONWebTokenAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PDFGeneratorAPI::TemplatesApi.new
opts = {
  name: 'name_example', # String | Filter template by name
  tags: 'tags_example', # String | Filter template by tags
  access: 'private', # String | Filter template by access type. No values returns all templates. private - returns only private templates, organization - returns only organization templates.
  page: 1, # Integer | Pagination: page to return
  per_page: 20, # Integer | Pagination: How many records to return per page
  order_by: 'id', # String | Field to sort the templates by. Ignored when `name` or `tags` is set.
  order_direction: 'asc', # String | Sort direction. Ignored when `name` or `tags` is set.
  search: 'Invoice' # String | Returns templates whose ID, name, tags, creation date or modification date contains the search value. Ignored when `name` or `tags` is set.
}

begin
  # Get templates
  result = api_instance.get_templates(opts)
  p result
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling TemplatesApi->get_templates: #{e}"
end
```

#### Using the get_templates_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InlineObject4>, Integer, Hash)> get_templates_with_http_info(opts)

```ruby
begin
  # Get templates
  data, status_code, headers = api_instance.get_templates_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InlineObject4>
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling TemplatesApi->get_templates_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** | Filter template by name | [optional] |
| **tags** | **String** | Filter template by tags | [optional] |
| **access** | **String** | Filter template by access type. No values returns all templates. private - returns only private templates, organization - returns only organization templates. | [optional][default to &#39;&#39;] |
| **page** | **Integer** | Pagination: page to return | [optional][default to 1] |
| **per_page** | **Integer** | Pagination: How many records to return per page | [optional][default to 15] |
| **order_by** | **String** | Field to sort the templates by. Ignored when &#x60;name&#x60; or &#x60;tags&#x60; is set. | [optional][default to &#39;updated_at&#39;] |
| **order_direction** | **String** | Sort direction. Ignored when &#x60;name&#x60; or &#x60;tags&#x60; is set. | [optional][default to &#39;desc&#39;] |
| **search** | **String** | Returns templates whose ID, name, tags, creation date or modification date contains the search value. Ignored when &#x60;name&#x60; or &#x60;tags&#x60; is set. | [optional] |

### Return type

[**InlineObject4**](InlineObject4.md)

### Authorization

[JSONWebTokenAuth](../README.md#JSONWebTokenAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## import_template

> <InlineObject18> import_template(import_template_request)

Import template

Creates a template from existing PDF

### Examples

```ruby
require 'time'
require 'pdf_generator_api_client'
# setup authorization
PDFGeneratorAPI.configure do |config|
  # Configure Bearer authorization (JWT): JSONWebTokenAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PDFGeneratorAPI::TemplatesApi.new
import_template_request = PDFGeneratorAPI::ImportTemplateBase64.new({template: PDFGeneratorAPI::ImportTemplateUrlTemplate.new({name: 'Invoice template'}), file_base64: 'file_base64_example'}) # ImportTemplateRequest | Import a PDF via URL or base64 string as template

begin
  # Import template
  result = api_instance.import_template(import_template_request)
  p result
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling TemplatesApi->import_template: #{e}"
end
```

#### Using the import_template_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InlineObject18>, Integer, Hash)> import_template_with_http_info(import_template_request)

```ruby
begin
  # Import template
  data, status_code, headers = api_instance.import_template_with_http_info(import_template_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InlineObject18>
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling TemplatesApi->import_template_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **import_template_request** | [**ImportTemplateRequest**](ImportTemplateRequest.md) | Import a PDF via URL or base64 string as template |  |

### Return type

[**InlineObject18**](InlineObject18.md)

### Authorization

[JSONWebTokenAuth](../README.md#JSONWebTokenAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## measure_text

> <MeasureText200Response> measure_text(measure_text_request)

Measure text

Lays out up to 20 texts the way a template's text components draw them and returns, for each, its width on one line, the lines it breaks into at the given width and its height, so a text box can be sized before the template is rendered. Font sizes are in pixels; widths and heights are in `unit`. A text is measured as given: `{placeholders}` are not filled in. A text containing HTML is measured for its height only, the height the template's layout gives it; its `width`, `lines` and `line_count` are `null`. 

### Examples

```ruby
require 'time'
require 'pdf_generator_api_client'
# setup authorization
PDFGeneratorAPI.configure do |config|
  # Configure Bearer authorization (JWT): JSONWebTokenAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PDFGeneratorAPI::TemplatesApi.new
measure_text_request = PDFGeneratorAPI::MeasureTextRequest.new({texts: [PDFGeneratorAPI::MeasureTextRequestTextsInner.new({text: 'Thank you for your order', width: 5.6, font_size: 12})]}) # MeasureTextRequest | 

begin
  # Measure text
  result = api_instance.measure_text(measure_text_request)
  p result
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling TemplatesApi->measure_text: #{e}"
end
```

#### Using the measure_text_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<MeasureText200Response>, Integer, Hash)> measure_text_with_http_info(measure_text_request)

```ruby
begin
  # Measure text
  data, status_code, headers = api_instance.measure_text_with_http_info(measure_text_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <MeasureText200Response>
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling TemplatesApi->measure_text_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **measure_text_request** | [**MeasureTextRequest**](MeasureTextRequest.md) |  |  |

### Return type

[**MeasureText200Response**](MeasureText200Response.md)

### Authorization

[JSONWebTokenAuth](../README.md#JSONWebTokenAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## open_editor

> <InlineObject3> open_editor(template_id, open_editor_request)

Open editor

Returns an unique URL which you can use to redirect your user to the editor from your application or use the generated URL as iframe source to show the editor within your application. When using iframe, make sure that your browser allows third-party cookies. 

### Examples

```ruby
require 'time'
require 'pdf_generator_api_client'
# setup authorization
PDFGeneratorAPI.configure do |config|
  # Configure Bearer authorization (JWT): JSONWebTokenAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PDFGeneratorAPI::TemplatesApi.new
template_id = 19375 # Integer | Template unique identifier
open_editor_request = PDFGeneratorAPI::OpenEditorRequest.new # OpenEditorRequest | 

begin
  # Open editor
  result = api_instance.open_editor(template_id, open_editor_request)
  p result
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling TemplatesApi->open_editor: #{e}"
end
```

#### Using the open_editor_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InlineObject3>, Integer, Hash)> open_editor_with_http_info(template_id, open_editor_request)

```ruby
begin
  # Open editor
  data, status_code, headers = api_instance.open_editor_with_http_info(template_id, open_editor_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InlineObject3>
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling TemplatesApi->open_editor_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **template_id** | **Integer** | Template unique identifier |  |
| **open_editor_request** | [**OpenEditorRequest**](OpenEditorRequest.md) |  |  |

### Return type

[**InlineObject3**](InlineObject3.md)

### Authorization

[JSONWebTokenAuth](../README.md#JSONWebTokenAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_template

> <InlineObject18> update_template(template_id, template_definition_update)

Update template

Updates template configuration. Each top-level field sent (name, layout, pages and the rest) replaces the stored one, so pages must be complete, with every component. A field left out keeps its stored value, the name included.

### Examples

```ruby
require 'time'
require 'pdf_generator_api_client'
# setup authorization
PDFGeneratorAPI.configure do |config|
  # Configure Bearer authorization (JWT): JSONWebTokenAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PDFGeneratorAPI::TemplatesApi.new
template_id = 19375 # Integer | Template unique identifier
template_definition_update = PDFGeneratorAPI::TemplateDefinitionUpdate.new # TemplateDefinitionUpdate | The template configuration to change

begin
  # Update template
  result = api_instance.update_template(template_id, template_definition_update)
  p result
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling TemplatesApi->update_template: #{e}"
end
```

#### Using the update_template_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InlineObject18>, Integer, Hash)> update_template_with_http_info(template_id, template_definition_update)

```ruby
begin
  # Update template
  data, status_code, headers = api_instance.update_template_with_http_info(template_id, template_definition_update)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InlineObject18>
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling TemplatesApi->update_template_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **template_id** | **Integer** | Template unique identifier |  |
| **template_definition_update** | [**TemplateDefinitionUpdate**](TemplateDefinitionUpdate.md) | The template configuration to change |  |

### Return type

[**InlineObject18**](InlineObject18.md)

### Authorization

[JSONWebTokenAuth](../README.md#JSONWebTokenAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## validate_template

> <InlineObject1> validate_template(template_definition_new)

Validate template

Validates if the provided template configuration matches the template JSON schema.

### Examples

```ruby
require 'time'
require 'pdf_generator_api_client'

api_instance = PDFGeneratorAPI::TemplatesApi.new
template_definition_new = PDFGeneratorAPI::TemplateDefinitionNew.new({name: 'Invoice template'}) # TemplateDefinitionNew | Template configuration

begin
  # Validate template
  result = api_instance.validate_template(template_definition_new)
  p result
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling TemplatesApi->validate_template: #{e}"
end
```

#### Using the validate_template_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InlineObject1>, Integer, Hash)> validate_template_with_http_info(template_definition_new)

```ruby
begin
  # Validate template
  data, status_code, headers = api_instance.validate_template_with_http_info(template_definition_new)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InlineObject1>
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling TemplatesApi->validate_template_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **template_definition_new** | [**TemplateDefinitionNew**](TemplateDefinitionNew.md) | Template configuration |  |

### Return type

[**InlineObject1**](InlineObject1.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

