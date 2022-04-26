1. Create a Developer account on Facebook using the below URL.

https://developers.facebook.com/apps/

2. Create a new app using the create app menu, as in below screenshot.

![image](https://user-images.githubusercontent.com/31096540/165253565-40303cab-26db-4f5c-981b-49ec59536d77.png)

3. Select app type as a consumer for login and user details.

![image](https://user-images.githubusercontent.com/31096540/165253977-e8eb0dbf-b0d9-4948-b9ef-278adc387c3b.png)


4. Mention the new app name and click create option.
![image](https://user-images.githubusercontent.com/31096540/165254060-a78dd33d-b643-486a-9c54-d2f2b8b199f3.png)

5. Select the tools menu on the top, and select Access token tool. And then create a token for user authentication.
![image](https://user-images.githubusercontent.com/31096540/165255571-32ff6136-5700-4ea0-b0ae-72cab8dc842e.png)

6. Use Get request using below url to get user information. Add bearer token for Autherization. And also mention the required fileds need from facebook API as part of query params.
https://graph.facebook.com/v13.0/me?fields=id,name,email,first_name,last_name,photos
![image](https://user-images.githubusercontent.com/31096540/165256094-b1f74279-080c-4ba7-a401-6f87fdbc5270.png)


![image](https://user-images.githubusercontent.com/31096540/165253035-7f6bc915-f6e6-44d5-832b-580b47099019.png)
