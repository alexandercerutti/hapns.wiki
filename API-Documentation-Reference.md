The flow of sending a notification is pretty easy:

- Decide which kind of notification you want to send;
- Decide which kind of `Connector` you want to use (`token` or `certificates`), based on your will or Apple requirements for the kind of notification (refer to [Know when to use push types @ Apple Developer](https://developer.apple.com/documentation/usernotifications/sending-notification-requests-to-apns#Know-when-to-use-push-types))
- Device which target you want to use (`Device` or `BroadcastChannel`)
- Send it :shipit:
- (opt) Analyze the outcome and check receiving

## Chosing the kind of notification

This package exposes one function per _PushType_. Each function has a signature and not all the functions accept the same payload.
The payload depends on some constraints defined in the Apple Documentation.

> [!NOTE]
> **Typescript only**
>
> All the notifications modules have a `NotificationCustomData` interface exposed, that can help ensuring the correctness of the
> payload being sent to the notification. This is called [Module Augmentation](https://www.typescriptlang.org/docs/handbook/declaration-merging.html#module-augmentation).
>
> Example:
> 
> ```ts
> declare module "hapns/notifications/AlertNotification" {
>   export interface NotificationCustomData {
>       myCustomField: number
>   }
> }

All the notifications objects accept some data that will have to respect this structure (changed, for readability).
Some notifications object 

```ts
interface NotificationData<NotificationPayload extends object, AppPayload extends object, Priority extends 1 | 5 | 10 = 1 | 5 | 10> {
	expiration?: number;
	collapseID?: string;
	priority?: Priority;
	payload?: NotificationPayload;
	appData?: AppPayload;
}
```

| Field Name   | Description |
| ------------ | ------------------------ |
| `expiration` | `apns-expiration` header |
| `collapseID` | `apns-collapse-id` header |
| `priority`   | `apns-priority` header. Some notifications push types constraint this to a subset of values. | 
| `payload`    | Content of the request body that will be set inside `aps` object |
| `appData`    | Content of the request body that will be set along with `aps` object |


### `AlertNotification`

```ts
function AlertNotification(
	topic: string,
	data: NotificationData,
): Notification<AlertNotificationBody>; 
```

| Name     | Value  |
|----------|---------------------------------------------|
| `topic`  | Application or Pass (Apple Wallet) BundleID |
| `data`   | 
