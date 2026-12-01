# PDFGeneratorAPI::TemplateLibraryApi

All URIs are relative to *https://us1.pdfgeneratorapi.com/api/v4*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**get_template_library**](TemplateLibraryApi.md#get_template_library) | **GET** /templates/library | Get template library |
| [**get_template_library_item**](TemplateLibraryApi.md#get_template_library_item) | **GET** /templates/library/{publicId} | Open template from the library |
| [**get_template_library_items**](TemplateLibraryApi.md#get_template_library_items) | **GET** /templates/library/items | Open several templates from the library |


## get_template_library

> <GetTemplateLibrary200Response> get_template_library(opts)

Get template library

Returns a list of publicly available templates from the template library. 

### Examples

```ruby
require 'time'
require 'pdf_generator_api_client'

api_instance = PDFGeneratorAPI::TemplateLibraryApi.new
opts = {
  tags: 'tags_example' # String | Filter template by tags
}

begin
  # Get template library
  result = api_instance.get_template_library(opts)
  p result
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling TemplateLibraryApi->get_template_library: #{e}"
end
```

#### Using the get_template_library_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetTemplateLibrary200Response>, Integer, Hash)> get_template_library_with_http_info(opts)

```ruby
begin
  # Get template library
  data, status_code, headers = api_instance.get_template_library_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetTemplateLibrary200Response>
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling TemplateLibraryApi->get_template_library_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **tags** | **String** | Filter template by tags | [optional] |

### Return type

[**GetTemplateLibrary200Response**](GetTemplateLibrary200Response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_template_library_item

> <InlineObject18> get_template_library_item(public_id, opts)

Open template from the library

Returns the template definition for a public template identified by its `public_id`. 

### Examples

```ruby
require 'time'
require 'pdf_generator_api_client'

api_instance = PDFGeneratorAPI::TemplateLibraryApi.new
public_id = 'bac8381bce1982e5f6957a0f52371336' # String | Resource public id
opts = {
  images: 'include' # String | `omit` replaces every file embedded in the definition with a short marker naming its type and size, such as `[omitted: image/png, 48 KB]`: an image given as a data URI (a component's `value`, a page's `backgroundImage`, an entry of `resources`) and the `backgroundPdf`. The rest of the definition is unchanged. A definition that still carries a marker cannot be saved: read the template with its images to change it, or change it with the template builder. `include`, the default, returns the definition whole. 
}

begin
  # Open template from the library
  result = api_instance.get_template_library_item(public_id, opts)
  p result
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling TemplateLibraryApi->get_template_library_item: #{e}"
end
```

#### Using the get_template_library_item_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InlineObject18>, Integer, Hash)> get_template_library_item_with_http_info(public_id, opts)

```ruby
begin
  # Open template from the library
  data, status_code, headers = api_instance.get_template_library_item_with_http_info(public_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InlineObject18>
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling TemplateLibraryApi->get_template_library_item_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **public_id** | **String** | Resource public id |  |
| **images** | **String** | &#x60;omit&#x60; replaces every file embedded in the definition with a short marker naming its type and size, such as &#x60;[omitted: image/png, 48 KB]&#x60;: an image given as a data URI (a component&#39;s &#x60;value&#x60;, a page&#39;s &#x60;backgroundImage&#x60;, an entry of &#x60;resources&#x60;) and the &#x60;backgroundPdf&#x60;. The rest of the definition is unchanged. A definition that still carries a marker cannot be saved: read the template with its images to change it, or change it with the template builder. &#x60;include&#x60;, the default, returns the definition whole.  | [optional][default to &#39;include&#39;] |

### Return type

[**InlineObject18**](InlineObject18.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_template_library_items

> <GetTemplateLibraryItems200Response> get_template_library_items(ids, opts)

Open several templates from the library

Returns the template definitions of up to 5 public templates in one call, in the order of `ids`. An unknown `public_id` answers 404. 

### Examples

```ruby
require 'time'
require 'pdf_generator_api_client'

api_instance = PDFGeneratorAPI::TemplateLibraryApi.new
ids = ['inner_example'] # Array<String> | The `public_id`s of the library templates to open, comma separated, at most 5 and each once.
opts = {
  images: 'include' # String | `omit` replaces every file embedded in the definition with a short marker naming its type and size, such as `[omitted: image/png, 48 KB]`: an image given as a data URI (a component's `value`, a page's `backgroundImage`, an entry of `resources`) and the `backgroundPdf`. The rest of the definition is unchanged. A definition that still carries a marker cannot be saved: read the template with its images to change it, or change it with the template builder. `include`, the default, returns the definition whole. 
}

begin
  # Open several templates from the library
  result = api_instance.get_template_library_items(ids, opts)
  p result
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling TemplateLibraryApi->get_template_library_items: #{e}"
end
```

#### Using the get_template_library_items_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetTemplateLibraryItems200Response>, Integer, Hash)> get_template_library_items_with_http_info(ids, opts)

```ruby
begin
  # Open several templates from the library
  data, status_code, headers = api_instance.get_template_library_items_with_http_info(ids, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetTemplateLibraryItems200Response>
rescue PDFGeneratorAPI::ApiError => e
  puts "Error when calling TemplateLibraryApi->get_template_library_items_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **ids** | [**Array&lt;String&gt;**](String.md) | The &#x60;public_id&#x60;s of the library templates to open, comma separated, at most 5 and each once. |  |
| **images** | **String** | &#x60;omit&#x60; replaces every file embedded in the definition with a short marker naming its type and size, such as &#x60;[omitted: image/png, 48 KB]&#x60;: an image given as a data URI (a component&#39;s &#x60;value&#x60;, a page&#39;s &#x60;backgroundImage&#x60;, an entry of &#x60;resources&#x60;) and the &#x60;backgroundPdf&#x60;. The rest of the definition is unchanged. A definition that still carries a marker cannot be saved: read the template with its images to change it, or change it with the template builder. &#x60;include&#x60;, the default, returns the definition whole.  | [optional][default to &#39;include&#39;] |

### Return type

[**GetTemplateLibraryItems200Response**](GetTemplateLibraryItems200Response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

