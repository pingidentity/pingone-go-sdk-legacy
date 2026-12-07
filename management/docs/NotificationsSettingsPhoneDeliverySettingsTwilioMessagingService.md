# NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Links** | Pointer to [**map[string]LinksHATEOASValue**](LinksHATEOASValue.md) |  | [optional] [readonly] 
**Id** | Pointer to **string** | A string that specifies the resource’s unique identifier. | [optional] [readonly] 
**Environment** | Pointer to [**ObjectEnvironment**](ObjectEnvironment.md) |  | [optional] 
**Provider** | [**EnumNotificationsSettingsPhoneDeliverySettingsProvider**](EnumNotificationsSettingsPhoneDeliverySettingsProvider.md) |  | 
**CreatedAt** | Pointer to **time.Time** | The time the resource was created. | [optional] [readonly] 
**UpdatedAt** | Pointer to **time.Time** | The time the resource was last updated. | [optional] [readonly] 
**Name** | **string** | The name of the Twilio Messaging Service sender. | 
**Sid** | **string** | The public ID of the Twilio account. | 
**AuthToken** | **string** | The secret key of the Twilio account. | 
**MessagingServices** | Pointer to [**[]NotificationsSettingsPhoneDeliverySettingsMessagingService**](NotificationsSettingsPhoneDeliverySettingsMessagingService.md) | The messaging services defined in the Twilio account. Returned by the API after the sender is created. On update, set &#x60;selected&#x60; to &#x60;true&#x60; for exactly one messaging service in the array; that service is used to send notifications.  | [optional] 

## Methods

### NewNotificationsSettingsPhoneDeliverySettingsTwilioMessagingService

`func NewNotificationsSettingsPhoneDeliverySettingsTwilioMessagingService(provider EnumNotificationsSettingsPhoneDeliverySettingsProvider, name string, sid string, authToken string, ) *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService`

NewNotificationsSettingsPhoneDeliverySettingsTwilioMessagingService instantiates a new NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNotificationsSettingsPhoneDeliverySettingsTwilioMessagingServiceWithDefaults

`func NewNotificationsSettingsPhoneDeliverySettingsTwilioMessagingServiceWithDefaults() *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService`

NewNotificationsSettingsPhoneDeliverySettingsTwilioMessagingServiceWithDefaults instantiates a new NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetLinks

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) GetLinks() map[string]LinksHATEOASValue`

GetLinks returns the Links field if non-nil, zero value otherwise.

### GetLinksOk

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) GetLinksOk() (*map[string]LinksHATEOASValue, bool)`

GetLinksOk returns a tuple with the Links field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinks

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) SetLinks(v map[string]LinksHATEOASValue)`

SetLinks sets Links field to given value.

### HasLinks

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) HasLinks() bool`

HasLinks returns a boolean if a field has been set.

### GetId

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) HasId() bool`

HasId returns a boolean if a field has been set.

### GetEnvironment

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) GetEnvironment() ObjectEnvironment`

GetEnvironment returns the Environment field if non-nil, zero value otherwise.

### GetEnvironmentOk

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) GetEnvironmentOk() (*ObjectEnvironment, bool)`

GetEnvironmentOk returns a tuple with the Environment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironment

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) SetEnvironment(v ObjectEnvironment)`

SetEnvironment sets Environment field to given value.

### HasEnvironment

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) HasEnvironment() bool`

HasEnvironment returns a boolean if a field has been set.

### GetProvider

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) GetProvider() EnumNotificationsSettingsPhoneDeliverySettingsProvider`

GetProvider returns the Provider field if non-nil, zero value otherwise.

### GetProviderOk

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) GetProviderOk() (*EnumNotificationsSettingsPhoneDeliverySettingsProvider, bool)`

GetProviderOk returns a tuple with the Provider field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProvider

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) SetProvider(v EnumNotificationsSettingsPhoneDeliverySettingsProvider)`

SetProvider sets Provider field to given value.


### GetCreatedAt

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### GetName

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) SetName(v string)`

SetName sets Name field to given value.


### GetSid

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) GetSid() string`

GetSid returns the Sid field if non-nil, zero value otherwise.

### GetSidOk

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) GetSidOk() (*string, bool)`

GetSidOk returns a tuple with the Sid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSid

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) SetSid(v string)`

SetSid sets Sid field to given value.


### GetAuthToken

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) GetAuthToken() string`

GetAuthToken returns the AuthToken field if non-nil, zero value otherwise.

### GetAuthTokenOk

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) GetAuthTokenOk() (*string, bool)`

GetAuthTokenOk returns a tuple with the AuthToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthToken

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) SetAuthToken(v string)`

SetAuthToken sets AuthToken field to given value.


### GetMessagingServices

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) GetMessagingServices() []NotificationsSettingsPhoneDeliverySettingsMessagingService`

GetMessagingServices returns the MessagingServices field if non-nil, zero value otherwise.

### GetMessagingServicesOk

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) GetMessagingServicesOk() (*[]NotificationsSettingsPhoneDeliverySettingsMessagingService, bool)`

GetMessagingServicesOk returns a tuple with the MessagingServices field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessagingServices

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) SetMessagingServices(v []NotificationsSettingsPhoneDeliverySettingsMessagingService)`

SetMessagingServices sets MessagingServices field to given value.

### HasMessagingServices

`func (o *NotificationsSettingsPhoneDeliverySettingsTwilioMessagingService) HasMessagingServices() bool`

HasMessagingServices returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


