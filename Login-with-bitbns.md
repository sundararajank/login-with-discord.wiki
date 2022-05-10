# 1. Create an App in Bitbns

 
![image](https://user-images.githubusercontent.com/31096540/167533711-1aee961c-2597-4d72-af12-2c541d46515f.png)

# 2. Create an app key and secret

![image](https://user-images.githubusercontent.com/31096540/167533850-5653d872-4a62-404f-a92c-aff44f9f4f4b.png)


Sample Key and secret key
    2anPHiFFAHqTs83
 
     =WHiu%txpHyt7?5M?6=21J8It4P3PX

# 3. Create a code challenger and code verifier, using the below code. ( require nodeJs)


    const randomstring = require("randomstring");
    const crypto = require("crypto");
    const base64url = require("base64url");

    const code_verifier = randomstring.generate(32);

    const base64Digest = crypto
    .createHash("sha256")
    .update(code_verifier)
    .digest("base64");

    console.log(base64Digest); // +PCBxoCJMdDloUVl1ctjvA6VNbY6fTg1P7PNhymbydM=

    const code_challenge = base64url.fromBase64(base64Digest);

    console.log(code_challenge);
    console.log(code_verifier);

# 4. Create auth code using the below URL(note before creating code
    * We need to have a call back URL mentioned in the app
    * Code challenge: Created using the nodejs code
    * Code challenge method: S256
    * Client id: It will be shown when creating an app.
    * Scope: TRADE, READONLY
    * State: some random string
 
 
   https://oauth.bitbns.com/oauth/dialog/authorize?response_type=code&redirect_uri=http://localhost:4000/test&scope=TRADE%20READONLY&code_challenge=Mue9mcTjlHX9FqlbNVw5xTcectkd2UVYBY2BZsfypQ8&code_challenge_method=S256&state=1234aaa&client_id=2anPHiFFAHqTs83
 
# 5. Copy the callback URL with code like this.
 
   http://localhost:4000/test?code=**jRCirZVuw7OPOy64_2102**&state=1234aaa&msg=Success
 
   Code: **jRCirZVuw7OPOy64_2102**
   **Code verifier: KDgiJoMpCH3BqBvCnLjxK1Mhgz0dFmjI (generated using nodejs code)**
 
# 6. Create a Bearer token now, using the below URL with params.
 
   https://oauth.bitbns.com/oauth/token

# 7. Sample ruby code for generating token:

    require "uri"
    require "net/http"

    url = URI("https://oauth.bitbns.com/oauth/token")

    https = Net::HTTP.new(url.host, url.port)
    https.use_ssl = true

    request = Net::HTTP::Post.new(url)
    request["Authorization"] = "Basic MmFuUEhpRkZBSHFUczgzOj1XSGl1JXR4cEh5dDc/NU0/Nj0yMUo4SXQ0UDNQWA=="
    request["Content-Type"] = "application/x-www-form-urlencoded"
    request.body = 
    "grant_type=authorization_code&code_verifier=KDgiJoMpCH3BqBvCnLjxK1Mhgz0dFmjI&client_id=2anPHiFFAHqTs83&code=GCDCoWOqbrUNtXwd_2102"

    response = https.request(request)
    puts response.read_body




