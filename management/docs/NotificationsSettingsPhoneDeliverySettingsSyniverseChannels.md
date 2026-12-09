# NotificationsSettingsPhoneDeliverySettingsSyniverseChannels

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Links** | Pointer to [**map[string]LinksHATEOASValue**](LinksHATEOASValue.md) |  | [optional] [readonly] 
**Id** | Pointer to **string** | A string that specifies the resource’s unique identifier. | [optional] [readonly] 
**Environment** | Pointer to [**ObjectEnvironment**](ObjectEnvironment.md) |  | [optional] 
**Provider** | [**EnumNotificationsSettingsPhoneDeliverySettingsProvider**](EnumNotificationsSettingsPhoneDeliverySettingsProvider.md) |  | 
**CreatedAt** | Pointer to **time.Time** | The time the resource was created. | [optional] [readonly] 
**UpdatedAt** | Pointer to **time.Time** | The time the resource was last updated. | [optional] [readonly] 
**Name** | **string** | The name you want to use for the Syniverse Channels provider. | 
**AuthToken** | **string** | The secret key of the Syniverse account. | 
**Channels** | Pointer to [**[]NotificationsSettingsPhoneDeliverySettingsSyniverseChannel**](NotificationsSettingsPhoneDeliverySettingsSyniverseChannel.md) | The channels defined in your Syniverse account. Returned when the Syniverse Channels sender is created. To select the channel used for sending notifications, send a PUT request that includes the full &#x60;channels&#x60; array with &#x60;selected&#x60; set to &#x60;true&#x60; for exactly one channel.  | [optional] 
**DeliveryConfigurationsExist** | Pointer to **bool** | Specifies whether your Syniverse account has a delivery configuration (webhook) defined for your PingOne environment. | [optional] 
**SmsTopicSubscription** | Pointer to [**NotificationsSettingsPhoneDeliverySettingsSyniverseTopicSubscription**](NotificationsSettingsPhoneDeliverySettingsSyniverseTopicSubscription.md) |  | [optional] 
**VoiceTopicSubscription** | Pointer to [**NotificationsSettingsPhoneDeliverySettingsSyniverseTopicSubscription**](NotificationsSettingsPhoneDeliverySettingsSyniverseTopicSubscription.md) |  | [optional] 

## Methods

### NewNotificationsSettingsPhoneDeliverySettingsSyniverseChannels

`func NewNotificationsSettingsPhoneDeliverySettingsSyniverseChannels(provider EnumNotificationsSettingsPhoneDeliverySettingsProvider, name string, authToken string, ) *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels`

NewNotificationsSettingsPhoneDeliverySettingsSyniverseChannels instantiates a new NotificationsSettingsPhoneDeliverySettingsSyniverseChannels object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNotificationsSettingsPhoneDeliverySettingsSyniverseChannelsWithDefaults

`func NewNotificationsSettingsPhoneDeliverySettingsSyniverseChannelsWithDefaults() *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels`

NewNotificationsSettingsPhoneDeliverySettingsSyniverseChannelsWithDefaults instantiates a new NotificationsSettingsPhoneDeliverySettingsSyniverseChannels object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetLinks

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) GetLinks() map[string]LinksHATEOASValue`

GetLinks returns the Links field if non-nil, zero value otherwise.

### GetLinksOk

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) GetLinksOk() (*map[string]LinksHATEOASValue, bool)`

GetLinksOk returns a tuple with the Links field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinks

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) SetLinks(v map[string]LinksHATEOASValue)`

SetLinks sets Links field to given value.

### HasLinks

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) HasLinks() bool`

HasLinks returns a boolean if a field has been set.

### GetId

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) HasId() bool`

HasId returns a boolean if a field has been set.

### GetEnvironment

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) GetEnvironment() ObjectEnvironment`

GetEnvironment returns the Environment field if non-nil, zero value otherwise.

### GetEnvironmentOk

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) GetEnvironmentOk() (*ObjectEnvironment, bool)`

GetEnvironmentOk returns a tuple with the Environment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironment

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) SetEnvironment(v ObjectEnvironment)`

SetEnvironment sets Environment field to given value.

### HasEnvironment

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) HasEnvironment() bool`

HasEnvironment returns a boolean if a field has been set.

### GetProvider

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) GetProvider() EnumNotificationsSettingsPhoneDeliverySettingsProvider`

GetProvider returns the Provider field if non-nil, zero value otherwise.

### GetProviderOk

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) GetProviderOk() (*EnumNotificationsSettingsPhoneDeliverySettingsProvider, bool)`

GetProviderOk returns a tuple with the Provider field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProvider

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) SetProvider(v EnumNotificationsSettingsPhoneDeliverySettingsProvider)`

SetProvider sets Provider field to given value.


### GetCreatedAt

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### GetName

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) SetName(v string)`

SetName sets Name field to given value.


### GetAuthToken

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) GetAuthToken() string`

GetAuthToken returns the AuthToken field if non-nil, zero value otherwise.

### GetAuthTokenOk

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) GetAuthTokenOk() (*string, bool)`

GetAuthTokenOk returns a tuple with the AuthToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthToken

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) SetAuthToken(v string)`

SetAuthToken sets AuthToken field to given value.


### GetChannels

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) GetChannels() []NotificationsSettingsPhoneDeliverySettingsSyniverseChannel`

GetChannels returns the Channels field if non-nil, zero value otherwise.

### GetChannelsOk

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) GetChannelsOk() (*[]NotificationsSettingsPhoneDeliverySettingsSyniverseChannel, bool)`

GetChannelsOk returns a tuple with the Channels field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChannels

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) SetChannels(v []NotificationsSettingsPhoneDeliverySettingsSyniverseChannel)`

SetChannels sets Channels field to given value.

### HasChannels

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) HasChannels() bool`

HasChannels returns a boolean if a field has been set.

### GetDeliveryConfigurationsExist

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) GetDeliveryConfigurationsExist() bool`

GetDeliveryConfigurationsExist returns the DeliveryConfigurationsExist field if non-nil, zero value otherwise.

### GetDeliveryConfigurationsExistOk

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) GetDeliveryConfigurationsExistOk() (*bool, bool)`

GetDeliveryConfigurationsExistOk returns a tuple with the DeliveryConfigurationsExist field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeliveryConfigurationsExist

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) SetDeliveryConfigurationsExist(v bool)`

SetDeliveryConfigurationsExist sets DeliveryConfigurationsExist field to given value.

### HasDeliveryConfigurationsExist

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) HasDeliveryConfigurationsExist() bool`

HasDeliveryConfigurationsExist returns a boolean if a field has been set.

### GetSmsTopicSubscription

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) GetSmsTopicSubscription() NotificationsSettingsPhoneDeliverySettingsSyniverseTopicSubscription`

GetSmsTopicSubscription returns the SmsTopicSubscription field if non-nil, zero value otherwise.

### GetSmsTopicSubscriptionOk

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) GetSmsTopicSubscriptionOk() (*NotificationsSettingsPhoneDeliverySettingsSyniverseTopicSubscription, bool)`

GetSmsTopicSubscriptionOk returns a tuple with the SmsTopicSubscription field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSmsTopicSubscription

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) SetSmsTopicSubscription(v NotificationsSettingsPhoneDeliverySettingsSyniverseTopicSubscription)`

SetSmsTopicSubscription sets SmsTopicSubscription field to given value.

### HasSmsTopicSubscription

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) HasSmsTopicSubscription() bool`

HasSmsTopicSubscription returns a boolean if a field has been set.

### GetVoiceTopicSubscription

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) GetVoiceTopicSubscription() NotificationsSettingsPhoneDeliverySettingsSyniverseTopicSubscription`

GetVoiceTopicSubscription returns the VoiceTopicSubscription field if non-nil, zero value otherwise.

### GetVoiceTopicSubscriptionOk

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) GetVoiceTopicSubscriptionOk() (*NotificationsSettingsPhoneDeliverySettingsSyniverseTopicSubscription, bool)`

GetVoiceTopicSubscriptionOk returns a tuple with the VoiceTopicSubscription field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVoiceTopicSubscription

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) SetVoiceTopicSubscription(v NotificationsSettingsPhoneDeliverySettingsSyniverseTopicSubscription)`

SetVoiceTopicSubscription sets VoiceTopicSubscription field to given value.

### HasVoiceTopicSubscription

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannels) HasVoiceTopicSubscription() bool`

HasVoiceTopicSubscription returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


