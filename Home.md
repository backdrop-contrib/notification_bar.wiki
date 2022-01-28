Welcome to the Notification Bar wiki!

## Editing the Notification content

Look under **Configuration > Content authoring > Notification bar** (admin/config/content/notifications).

## Permissions

Don't forget to check permissions to grant users the ability to view and/or edit the Notification Bar.

## Overriding colors

There is a checkbox in the settings that allows you to turn off the entire CSS file which this module provides. You can copy the CSS from the file into your own theme and make adjustments there for the colors and layout of the notification bar. If you're happy with the structure/layout and just want to adjust the colors, you can use this code in your theme's CSS (or in CSS Injector, for example) to override the colors and leave the structure of the notification bar, as long as you keep the "Load default CSS" checkbox checked.

```
/* Override notification bar colors. */
:root #notification-bar-messages {
  --notification-bar-bg-color: #f4eec1;
  --notification-label-bg-color: #e04638;
  --notification-label-text-color: #fff;
  --notification-message-text-color: #000;
  --notification-cta-bg-color: transparent;
  --notification-cta-bg-hover-color: rgba(255,255,255,.6);
  --notification-cta-text-color: #ce3c2f;
}

```