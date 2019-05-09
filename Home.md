Welcome to the hassio_shelly_cloud wiki!

# Time-driven Polling strategy
The custom-component is based on a **time-driven (polling) strategy**. It means that periodically a polling action is actuated to update the status of the Shelly Cloud devices.

The polling action uses the information that can be grabbed from the [https://my.shelly.cloud](https://my.shelly.cloud/) web page. The polling action can be distinguished in the following phases:

1. Login
2. List of devices
3. Status of devices

## Login
The objective of this phase is to get the **token** that will be necessary for the following phases. 

In order to get the token, it is necessary to perform a **HTTP POST request** to the following URL: `https://api.shelly.cloud/auth/login`.

In the HTTP POST request, must be defined the following **POST parameters**:
* `email`: the e-mail provided when you registered to Shelly Cloud;
* `password`: the password provided when you registered to Shelly Cloud, **hashed using SHA1 protocol**;

If everything goes well you should receive as response like this:

```
{
    "isok": true,
    "data": {
        "token": "<TOKEN>",
        "lang": "it",
        "timezone": "Europe/Rome",
        "user_api_url": "https://shelly-2-eu.shelly.cloud",
        "notifications_urls":["https://shelly-2-eu.shelly.cloud:6110"]
    }
}
```

You should keep note of the `<TOKEN>` string for the next phases.

If you get this error:
```
2019-05-09 19:06:56 ERROR (MainThread) [shelly_cloud_init] wrong_instance : Could not fullfil query, please re-login!
```
it means that ???


## List of devices
The objective of this phase is to get the list of devices you can monitor and control with the given account. 

In order to get the list, it is necessary to perform a **HTTP POST request** to the following URL: `https://shelly-2-eu.shelly.cloud/interface/device/list`.

In the HTTP POST request, must be defined the following **header option**:
* `Authorization: Bearer <TOKEN>`

## Status of devices
The objective of this phase is to get the status of all the devices you can monitor and control with the given account. 

In order to get the list, it is necessary to perform a **HTTP GET request** to the following URL: `https://shelly-2-eu.shelly.cloud/device/all_status?_=<CURRENT_TIMESTAMP>`.

Where `<CURRENT_TIMESTAMP>` represents the number of seconds since the epoch, as seconds. Note that the "epoch" is defined as the start of January 1st, 1970 in UTC.

In the HTTP GET request, must be defined the following **header option**:
* `Authorization: Bearer <TOKEN>`

# Event-driven strategy
The main drawback of a time-driven strategy is that periodically you have to poll the device list and their status. If nothing changes, that poll is useless. If something changes after a poll, you'll get informed about it only during the next poll.

An event-driven strategy overcome these issues, establishing a continuous communication between the Cloud and the custom-component. To implement an event-driven strategy, the Shelly Cloud server offer a mechanism called **websocket**.

In order to setup a websocket, you shoud take note of the list of `notifications_urls` get during the above mentioned [Login](#login) phase.

**How to establish a websocket from the `notifications_urls` ???**
