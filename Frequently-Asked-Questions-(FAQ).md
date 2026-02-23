## The plugin isn't working and I'm seeing a warning about two-factor in the logs. What do I do?
For several years now, Alarm.com has been silently moving customers to have two-factor authentication enabled on their account. This is a good thing for security reasons, but can cause issue with this plugin. To enable two-factor support in this plugin, see [this wiki page](https://github.com/node-alarm-dot-com/homebridge-node-alarm-dot-com/wiki/Two-Factor-Authentication-Support).

## I do not have two-factor on my account but still see the error, what gives?
Enable two-factor on your account and follow the link above to get the plugin working. Seriously. Alarm.com will pretend that two-factor is off but have it silently enabled on your account. Plus, you DEFINITELY want two-factor authentication on your security system's account!

## I'm having an issue getting this plugin to work with Telus Security
See this issue for some information on getting this plugin working with Telus Security:
https://github.com/node-alarm-dot-com/homebridge-node-alarm-dot-com/issues/125

## Some of my sensors say they are triggered (doors open, smoke detected, etc) when they are not. Why is this?
It appears that this can happen when you have sensors that are not monitored. This may appear as "monitored" in the customer portal, or "activity monitoring" in the technician portal. Alarm.com will return these sensors to us, but the state is not correct since they are not being monitored. A future version of the plugin will likely ignore these sensors.

<img max-height="340" alt="sensor_monitoring" src="https://github.com/user-attachments/assets/cbb17d37-9df0-48cb-be22-3ae4976318e3" />

<img height="120" alt="incorrect_sensor" src="https://github.com/user-attachments/assets/ae761c67-7f6e-4dbb-8c01-e0cbca84457a" />
