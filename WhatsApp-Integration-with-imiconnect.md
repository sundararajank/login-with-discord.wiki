1. Get the application service key from the https://textlocal-india.imiconnect.io/login

2. Add body parameters to send a one-way message to the target user.
URL:  https://api.imiconnect.io/resources/v1/messaging
Request Type: POST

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

5. To send documents to WhatsApp, follow the below play load.

```json
{
   "appid":"<app-id>",
   "deliverychannel":"whatsapp",
   "message":{
      "template":"1076812082678169",
      "parameters":{
         "variable1":"Name Variable",
         "document":{
            "link":"<publicly accessible document url>",
            "filename":"<file name>"
         }
      }
   },
   "destination":[
      {
         "waid":[
            "919XXXXXXXXX"
         ]
      }
   ]
}
```

6. To send an image.

```json
{
   "appid":"<app-id>",
   "deliverychannel":"whatsapp",
   "message":{
      "template":"1076812082678169",
      "parameters":{
         "variable1":"Name Variable",
         "image":{
            "link":"<publicly accessible document url>",
            "filename":"<file name>"
         }
      }
   },
   "destination":[
      {
         "waid":[
            "919XXXXXXXXX"
         ]
      }
   ]
}
```

7. To send a video

```json
{
   "appid":"<app-id>",
   "deliverychannel":"whatsapp",
   "message":{
      "template":"313483239706552",
      "parameters":{
         "variable1":"Sathish",
         "video":{
            "link":"http://techslides.com/demos/sample-videos/small.mp4",
            "filename":"Introduction"
         }
      }
   },
   "destination":[
      {
         "waid":[
            "9XXXXXXXXX"
         ]
      }
   ]
}
```

8. To Send a session message. To use this session message, the User has to trigger the **Hi** message to the default business phone number shared by the vendor.

```json
{
   "appid":"<app-id>",
   "deliverychannel":"whatsapp",
   "channels":{
      "OTT-Messaging":{
         "wa":{
            "type":"text",
            "text":{
               "body":"This is a whatsapp message"
            }
         }
      }
   },
   "destination":[
      {
         "waid":[
            "9XXXXXXXXXXX"
         ]
      }
   ]
}
```