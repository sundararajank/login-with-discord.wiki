1. Get the application service key from the https://textlocal-india.imiconnect.io/login

2. Add body parameters to send a one-way message to the target user.

```json
{
    "appid": "a_157354522561438800",
    "deliverychannel": "whatsapp",
    "message": {
        "template": "513972242591830",
        "parameters": {
            "variable1": "Sundararajan! Greetings! from Guardian Link",
            "variable2": "GL1234578"
        }
    },
    "destination": [
        {
            "waid": [
                "91XXXXXXXXXX" --> enter whatsapp number
            ]
        }
    ]
}
```

3. Add the application service key and content type like below. if the content type is not specified correctly then the service call will fail.

![image](https://user-images.githubusercontent.com/31096540/164459734-4521de31-9040-471e-94ed-d68e7bd4b4e6.png)


4. The response from the API call will like below.
```json
{
    "response": [
        {
            "code": "1001",
            "transid": "5a041485-f49b-4125-9e39-8d01169643c6",
            "description": "Queued",
            "correlationid": ""
        }
    ]
}

```