# OpenAPI\Client\SkeletonAdminApi



All URIs are relative to https://custom.polario.de/api, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**skeletonAdminHistoryGet()**](SkeletonAdminApi.md#skeletonAdminHistoryGet) | **GET** /skeleton/admin/history | Get skeleton history list |
| [**skeletonAdminHistorySearchPost()**](SkeletonAdminApi.md#skeletonAdminHistorySearchPost) | **POST** /skeleton/admin/history/search | Create cursor skeleton history list |
| [**skeletonAdminIdHistoryGet()**](SkeletonAdminApi.md#skeletonAdminIdHistoryGet) | **GET** /skeleton/admin/{id}/history | Create cursor skeleton history list |


## `skeletonAdminHistoryGet()`

```php
skeletonAdminHistoryGet($cursor, $page, $session, $limit): \OpenAPI\Client\Model\HistoryEntryResponse[]
```

Get skeleton history list

This endpoint retrieves all history list entries for a cursor.  Cursor could be created here: POST /skeleton/admin/history/search  Cursor could be created here: GET /skeleton/admin/{id}/history  _accessible without permission_

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\SkeletonAdminApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$cursor = 'cursor_example'; // string | id of the cursor used for pagination; required if page is set
$page = 56; // int | current page index of the cursor used for pagination; required if cursor is set
$session = 'session_example'; // string | JWT
$limit = 56; // int | amount of results per page (1 ... 100)

try {
    $result = $apiInstance->skeletonAdminHistoryGet($cursor, $page, $session, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SkeletonAdminApi->skeletonAdminHistoryGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **cursor** | **string**| id of the cursor used for pagination; required if page is set | |
| **page** | **int**| current page index of the cursor used for pagination; required if cursor is set | |
| **session** | **string**| JWT | |
| **limit** | **int**| amount of results per page (1 ... 100) | [optional] |

### Return type

[**\OpenAPI\Client\Model\HistoryEntryResponse[]**](../Model/HistoryEntryResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `skeletonAdminHistorySearchPost()`

```php
skeletonAdminHistorySearchPost($session, $request): \OpenAPI\Client\Model\PaginationCursorResponse
```

Create cursor skeleton history list

This endpoint returns a cursor for list skeleton history entries in admin representation with applied filter and sort options. In case of cursor response total will be 0 the status 204 with not content is returned instead.  _only accessible with permission_ : `\"ManageContent\"` `\"ManageProjects\"`  _fully accessible with permission_ : `\"ManageContent\"` `\"ManageProjects\"`

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\SkeletonAdminApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$session = 'session_example'; // string | JWT
$request = new \OpenAPI\Client\Model\HistoryCursorRequest(); // \OpenAPI\Client\Model\HistoryCursorRequest | options to create cursor

try {
    $result = $apiInstance->skeletonAdminHistorySearchPost($session, $request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SkeletonAdminApi->skeletonAdminHistorySearchPost: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **session** | **string**| JWT | |
| **request** | [**\OpenAPI\Client\Model\HistoryCursorRequest**](../Model/HistoryCursorRequest.md)| options to create cursor | |

### Return type

[**\OpenAPI\Client\Model\PaginationCursorResponse**](../Model/PaginationCursorResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `skeletonAdminIdHistoryGet()`

```php
skeletonAdminIdHistoryGet($id, $session): \OpenAPI\Client\Model\PaginationCursorResponse
```

Create cursor skeleton history list

This endpoint returns a cursor for complete history entries list for a skeleton. In case of cursor response total will be 0 the status 204 with not content is returned instead.  _only accessible with permission_ : `\"ManageContent\"` `\"ManageProjects\"`  _fully accessible with permission_ : `\"ManageContent\"` `\"ManageProjects\"`

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\SkeletonAdminApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$id = 'id_example'; // string | Skeleton ID
$session = 'session_example'; // string | JWT

try {
    $result = $apiInstance->skeletonAdminIdHistoryGet($id, $session);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SkeletonAdminApi->skeletonAdminIdHistoryGet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| Skeleton ID | |
| **session** | **string**| JWT | |

### Return type

[**\OpenAPI\Client\Model\PaginationCursorResponse**](../Model/PaginationCursorResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
