# NotificationsSettingsPhoneDeliverySettingsSyniverseChannel

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | The Syniverse ID for the channel. | 
**Name** | **string** | The name of the channel. | 
**Priority** | **string** | The priority set for the channel in the Syniverse account. | 
**Capabilities** | Pointer to [**[]EnumNotificationsSettingsPhoneDeliverySettingsCustomNumbersCapability**](EnumNotificationsSettingsPhoneDeliverySettingsCustomNumbersCapability.md) | The capabilities defined for the channel in the Syniverse account.  The API validates these values against the phone delivery capabilities (&#x60;SMS&#x60;, &#x60;VOICE&#x60;) and rejects unknown values.  | [optional] 
**Available** | **bool** | Specifies whether the channel is still available in the Syniverse account. | 
**CreatedAt** | **time.Time** | The time the channel was created. | 
**Selected** | **bool** | Specifies whether the channel is selected by the admin for sending messages. Only one channel per Syniverse Channels sender can be selected. | 

## Methods

### NewNotificationsSettingsPhoneDeliverySettingsSyniverseChannel

`func NewNotificationsSettingsPhoneDeliverySettingsSyniverseChannel(id string, name string, priority string, available bool, createdAt time.Time, selected bool, ) *NotificationsSettingsPhoneDeliverySettingsSyniverseChannel`

NewNotificationsSettingsPhoneDeliverySettingsSyniverseChannel instantiates a new NotificationsSettingsPhoneDeliverySettingsSyniverseChannel object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNotificationsSettingsPhoneDeliverySettingsSyniverseChannelWithDefaults

`func NewNotificationsSettingsPhoneDeliverySettingsSyniverseChannelWithDefaults() *NotificationsSettingsPhoneDeliverySettingsSyniverseChannel`

NewNotificationsSettingsPhoneDeliverySettingsSyniverseChannelWithDefaults instantiates a new NotificationsSettingsPhoneDeliverySettingsSyniverseChannel object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannel) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannel) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannel) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannel) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannel) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannel) SetName(v string)`

SetName sets Name field to given value.


### GetPriority

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannel) GetPriority() string`

GetPriority returns the Priority field if non-nil, zero value otherwise.

### GetPriorityOk

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannel) GetPriorityOk() (*string, bool)`

GetPriorityOk returns a tuple with the Priority field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPriority

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannel) SetPriority(v string)`

SetPriority sets Priority field to given value.


### GetCapabilities

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannel) GetCapabilities() []EnumNotificationsSettingsPhoneDeliverySettingsCustomNumbersCapability`

GetCapabilities returns the Capabilities field if non-nil, zero value otherwise.

### GetCapabilitiesOk

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannel) GetCapabilitiesOk() (*[]EnumNotificationsSettingsPhoneDeliverySettingsCustomNumbersCapability, bool)`

GetCapabilitiesOk returns a tuple with the Capabilities field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCapabilities

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannel) SetCapabilities(v []EnumNotificationsSettingsPhoneDeliverySettingsCustomNumbersCapability)`

SetCapabilities sets Capabilities field to given value.

### HasCapabilities

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannel) HasCapabilities() bool`

HasCapabilities returns a boolean if a field has been set.

### GetAvailable

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannel) GetAvailable() bool`

GetAvailable returns the Available field if non-nil, zero value otherwise.

### GetAvailableOk

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannel) GetAvailableOk() (*bool, bool)`

GetAvailableOk returns a tuple with the Available field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvailable

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannel) SetAvailable(v bool)`

SetAvailable sets Available field to given value.


### GetCreatedAt

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannel) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannel) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannel) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetSelected

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannel) GetSelected() bool`

GetSelected returns the Selected field if non-nil, zero value otherwise.

### GetSelectedOk

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannel) GetSelectedOk() (*bool, bool)`

GetSelectedOk returns a tuple with the Selected field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSelected

`func (o *NotificationsSettingsPhoneDeliverySettingsSyniverseChannel) SetSelected(v bool)`

SetSelected sets Selected field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


