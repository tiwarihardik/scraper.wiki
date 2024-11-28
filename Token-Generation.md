# Token Generation

To integrate with our Scraper API, you will need to provide a valid **Bearer Token** in the authorization header of each request. This token acts as a security mechanism to ensure that only authorized users can access the API.

## Generating Your Bearer Token

You can easily generate a random Bearer Token for your own web API instance using the **[[Bearer Gen](https://tiwarihardik.github.io/bearergen/)](https://tiwarihardik.github.io/bearergen/)** tool.

Follow these steps to generate your token:

### Step 1: Visit the Token Generator
Go to the **[[Bearer Gen](https://tiwarihardik.github.io/bearergen/)](https://tiwarihardik.github.io/bearergen/)** page in your browser.

### Step 2: Generate a Token
Once you're on the page, simply click the **Generate Token** button to create a new random Bearer Token.

### Step 3: Copy or Download the Token
- After generating the token, you can copy it to your clipboard by clicking the **Copy to Clipboard** button.
- You can also download the token as a `.env` file by clicking the **Download .env File** button. This file will contain the token in the format:
  ```
  BEARER_TOKEN=<your_generated_token>
  ```

### Step 4: Use the Token in Your API Requests
Include the generated Bearer Token in the `Authorization` header of your API requests like so:

```bash
Authorization: Bearer <your_generated_token>
```

This will authenticate your requests to the Scraper API.

### Example API Request
Here's an example of how to use the Bearer Token when making an API request:

```bash
curl -X GET "https://your-api-endpoint.com/scrape?url=https://example.com" \
  -H "Authorization: Bearer <your_generated_token>"
```

Replace `<your_generated_token>` with the token you generated and `https://your-api-endpoint.com` with your actual API endpoint.

---

With these simple steps, you can easily generate a secure Bearer Token for your web API instance and use it to authenticate your requests.

