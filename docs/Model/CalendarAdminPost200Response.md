# CalendarAdminPost200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**access** | [**\OpenAPI\Client\Model\ModelAccess**](ModelAccess.md) | part 1 from authorization.AccessResponse | [optional]
**access_edit_allowed** | **bool** | part 2 from authorization.AccessResponse | [optional]
**create_accesses** | [**array<string,\OpenAPI\Client\Model\ModelOperationAccess>**](ModelOperationAccess.md) | property enums: &#x60;\&quot;CalendarEntry\&quot;&#x60; | [optional]
**description** | **string** |  | [optional]
**detail** | [**\OpenAPI\Client\Model\CalendarResponseDetailModelPart**](CalendarResponseDetailModelPart.md) |  | [optional]
**entries_count** | **int** |  | [optional]
**id** | **string** |  | [optional]
**items** | [**\OpenAPI\Client\Model\CalendarSwagResponseCalendarItem[]**](CalendarSwagResponseCalendarItem.md) |  | [optional]
**list_settings** | [**\OpenAPI\Client\Model\ModelCalendarListSettings**](ModelCalendarListSettings.md) |  | [optional]
**period** | [**\OpenAPI\Client\Model\ModelDatePeriod**](ModelDatePeriod.md) |  | [optional]
**project_id** | **string** |  | [optional]
**selections** | [**\OpenAPI\Client\Model\SelectionAPIResponseAdmin[]**](SelectionAPIResponseAdmin.md) |  | [optional]
**title** | **string** |  | [optional]
**type** | **string** |  | [optional]
**view_mode** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
