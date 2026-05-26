app/
 ├── bluetooth/
 ├── notification/
 ├── autoreply/
 ├── driving/
 ├── ui/
 └── settings/

#########################################
Main Android services:

DrivingModeService
NotificationReplyService
BluetoothReceiver
AutoReplyManager

#########################################
Permissions:

BLUETOOTH_CONNECT
POST_NOTIFICATIONS
RECEIVE_SMS
SEND_SMS
FOREGROUND_SERVICE
BIND_NOTIFICATION_LISTENER_SERVICE

#########################################
app flow:

Car BT connected
→ Driving mode ON
→ Incoming WhatsApp notification
→ Detect reply action
→ Send auto-reply

#########################################