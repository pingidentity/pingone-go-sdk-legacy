# NotificationsSettingsPhoneDeliverySettingsMessagingService

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**MessagingServiceId** | **string** | The ID of the messaging service defined in the Twilio account. | 
**Name** | **string** | The name of the messaging service defined in the Twilio account. | 
**Selected** | **bool** | Specifies whether the messaging service is selected by the admin for sending messages. Only one messaging service in the array can be selected. | 

## Methods

### NewNotificationsSettingsPhoneDeliverySettingsMessagingService

`func NewNotificationsSettingsPhoneDeliverySettingsMessagingService(messagingServiceId string, name string, selected bool, ) *NotificationsSettingsPhoneDeliverySettingsMessagingService`

NewNotificationsSettingsPhoneDeliverySettingsMessagingService instantiates a new NotificationsSettingsPhoneDeliverySettingsMessagingService object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNotificationsSettingsPhoneDeliverySettingsMessagingServiceWithDefaults

`func NewNotificationsSettingsPhoneDeliverySettingsMessagingServiceWithDefaults() *NotificationsSettingsPhoneDeliverySettingsMessagingService`

NewNotificationsSettingsPhoneDeliverySettingsMessagingServiceWithDefaults instantiates a new NotificationsSettingsPhoneDeliverySettingsMessagingService object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMessagingServiceId

`func (o *NotificationsSettingsPhoneDeliverySettingsMessagingService) GetMessagingServiceId() string`

GetMessagingServiceId returns the MessagingServiceId field if non-nil, zero value otherwise.

### GetMessagingServiceIdOk

`func (o *NotificationsSettingsPhoneDeliverySettingsMessagingService) GetMessagingServiceIdOk() (*string, bool)`

GetMessagingServiceIdOk returns a tuple with the MessagingServiceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessagingServiceId

`func (o *NotificationsSettingsPhoneDeliverySettingsMessagingService) SetMessagingServiceId(v string)`

SetMessagingServiceId sets MessagingServiceId field to given value.


### GetName

`func (o *NotificationsSettingsPhoneDeliverySettingsMessagingService) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *NotificationsSettingsPhoneDeliverySettingsMessagingService) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *NotificationsSettingsPhoneDeliverySettingsMessagingService) SetName(v string)`

SetName sets Name field to given value.


### GetSelected

`func (o *NotificationsSettingsPhoneDeliverySettingsMessagingService) GetSelected() bool`

GetSelected returns the Selected field if non-nil, zero value otherwise.

### GetSelectedOk

`func (o *NotificationsSettingsPhoneDeliverySettingsMessagingService) GetSelectedOk() (*bool, bool)`

GetSelectedOk returns a tuple with the Selected field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSelected

`func (o *NotificationsSettingsPhoneDeliverySettingsMessagingService) SetSelected(v bool)`

SetSelected sets Selected field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


