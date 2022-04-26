Welcome to the login-with-discord wiki!

1. Create a developer account in discord using this url.

https://discord.com/developers/applications

2. Create a new application.

![image](https://user-images.githubusercontent.com/31096540/164182982-748c2934-ed0c-4cfd-957d-24c27867d8e6.png)

3. Create an application with a new name using below dialog box.

![image](https://user-images.githubusercontent.com/31096540/164183274-5546e3b6-6e65-4a9c-a39e-b9aec1a606c1.png)

4. Add required details(optional). And copy your app id, this will be used for all your queries to the discord application.

![image](https://user-images.githubusercontent.com/31096540/164183519-b8e12d5b-852f-493d-a924-e3ee501e9231.png)

5. Setting up Oauth2 with callback URLs and getting the client secret key to generate tokens later.

![image](https://user-images.githubusercontent.com/31096540/164184425-d934a459-815c-4b6f-b43a-e19a19e0e895.png)

6. How to create tokens using discord APIs. Refer to the below documents for more details.

https://discord.com/developers/docs/topics/oauth2

7. How to create Oauth2 tokens using postman.

Copy client secret and client id from discord Oauth2 app.

![image](https://user-images.githubusercontent.com/31096540/164185981-e19686ea-1359-4c05-8787-ec47cdd5f01d.png)

Here is the input to create a token from the postman page.

![image](https://user-images.githubusercontent.com/31096540/164187151-b48cf5dd-bba1-4b0c-9be1-df395aa0493e.png)

This will redirect to authorize page like below, if not then there must be a problem in the callback URL or in the scope.

![image](https://user-images.githubusercontent.com/31096540/164187401-bb0787bf-727a-45a0-935d-75adbc7005a7.png)


8. Use this Bearer token to get user details in our application using the below post request <baseapi url>/api/v1/logingwithdiscord

![image](https://user-images.githubusercontent.com/31096540/164187792-4e9ad9fd-4014-46cc-9326-fb92d79c4b78.png)

9. Base API will return the login with token detail if it is able to get user email and other details. 

10. If the user submits with an invalid token then they will get the below responses.

![image](https://user-images.githubusercontent.com/31096540/164188951-33fd2985-f667-4605-95df-e7d11ab5c083.png)

11. If the correct discord token is sent then they will get the below responses.

![image](https://user-images.githubusercontent.com/31096540/164189525-2c9155cd-60c4-4c13-aee5-b3fd6214586b.png)


