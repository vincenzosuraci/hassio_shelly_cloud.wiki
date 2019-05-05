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

In the HTTP POST request, must be defined the following POST parameters:
* `email`: the e-mail provided when you registered to Shelly Cloud;
* `password`: the password provided when you registered to Shelly Cloud, **hashed using SHA1 protocol**;

If everything goes well you should receive as response like this:

`{"isok":true,"data":{"token":"eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwczpcL1wvYXBpLnNoZWxseS5jbG91ZFwvIiwic3ViIjoiU2hlbGx5IENsb3VkIiwiaWF0IjoxNTU3MDU4NzAxLCJleHAiOjE1NTcxNDUxMDEsInVzZXJfaWQiOiIxOTc0MCIsImxvZ2luX2lkIjoiNDQxNzQzNyIsInVzZXJfYXBpX3VybCI6Imh0dHBzOlwvXC9zaGVsbHktMi1ldS5zaGVsbHkuY2xvdWQifQ.KfL7P3Td5T7VytyCxtx3jed50675CaI6jXdxE3jFZWA","lang":"it","timezone":"Europe\/Rome","user_api_url":"https:\/\/shelly-2-eu.shelly.cloud","notifications_urls":["https:\/\/shelly-2-eu.shelly.cloud:6110"]}}`