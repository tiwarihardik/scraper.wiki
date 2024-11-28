
<html>
<body>
<!--StartFragment--><html><head></head><body><h3><strong>Postman Documentation</strong></h3>
<hr>
<h2><strong>Overview</strong></h2>
<p>This wiki page provides detailed instructions to use the Web Scraper API with <strong>Postman</strong>. The API allows users to scrape public websites for structured data, including headings, links, images, metadata, and full content.</p>
<hr>
<h2><strong>Setup</strong></h2>
<ol>
<li><strong>Install Postman</strong>: <a href="https://www.postman.com/downloads/">Download Postman</a>.</li>
<li><strong>Obtain Bearer Token</strong>:
<ul>
<li>Retrieve the <code inline="">BEARER_TOKEN</code> from your <code inline="">.env</code> file or environment variables.</li>
</ul>
</li>
<li><strong>Set up Environment</strong> in Postman:
<ul>
<li>Go to <strong>Environments</strong> in Postman.</li>
<li>Create a new environment and add the following variable:
<ul>
<li><strong>Key</strong>: <code inline="">BEARER_TOKEN</code></li>
<li><strong>Value</strong>: Your token.</li>
</ul>
</li>
</ul>
</li>
</ol>
<hr>
<h2><strong>API Endpoints</strong></h2>
<h3><strong>1. Scrape Website</strong></h3>
<p><strong>Description</strong>: Extracts structured information from the provided webpage URL.</p>
<h4><strong>Request</strong></h4>
<ul>
<li><strong>Method</strong>: <code inline="">GET</code></li>
<li><strong>Endpoint</strong>: <code inline="">/scrape</code></li>
<li><strong>Base URL</strong>: <code inline="">http://&lt;your-deployment-url&gt;</code></li>
</ul>
<h4><strong>Headers</strong></h4>

Key | Value
-- | --
Authorization | Bearer {{BEARER_TOKEN}}


</li>
</ul>
<hr>
<h2><strong>Collection for Postman</strong></h2>
<h3><strong>Steps to Import Postman Collection</strong>:</h3>
<ol>
<li>Download the collection JSON file from the repository: <a href="https://chatgpt.com/?temporary-chat=true#">Postman Collection</a>.</li>
<li>Open Postman and click on <strong>Import</strong>.</li>
<li>Upload the JSON file to import the collection.</li>
<li>The collection includes:
<ul>
<li>Pre-configured <code inline="">GET /scrape</code> request.</li>
<li>Environment variable placeholder for <code inline="">BEARER_TOKEN</code>.</li>
</ul>
</li>
</ol>
<hr>
<h2><strong>Notes</strong></h2>
<ol>
<li>Ensure that the provided <code inline="">url</code> parameter is publicly accessible and does not require authentication.</li>
<li>The API is rate-limited to <strong>100 requests per hour</strong>. If you exceed this limit, you will receive a <code inline="">429</code> response.</li>
</ol>
<hr>
<p>This wiki should provide users with a step-by-step guide to test and interact with the API using Postman effectively.</p></body></html><!--EndFragment-->
</body>
</html>### **Wiki Page: Postman Documentation for Web Scraper API**

---

## **Overview**
This wiki page provides detailed instructions to use the Web Scraper API with **Postman**. The API allows users to scrape public websites for structured data, including headings, links, images, metadata, and full content.

---

## **Setup**
1. **Install Postman**: [[Download Postman](https://www.postman.com/downloads/)](https://www.postman.com/downloads/).
2. **Obtain Bearer Token**:
   - Retrieve the `BEARER_TOKEN` from your `.env` file or environment variables.
3. **Set up Environment** in Postman:
   - Go to **Environments** in Postman.
   - Create a new environment and add the following variable:
     - **Key**: `BEARER_TOKEN`
     - **Value**: Your token.

---

## **API Endpoints**

### **1. Scrape Website**
**Description**: Extracts structured information from the provided webpage URL.

#### **Request**
- **Method**: `GET`
- **Endpoint**: `/scrape`
- **Base URL**: `http://<your-deployment-url>`

#### **Headers**
| **Key**           | **Value**                              |
|--------------------|----------------------------------------|
| `Authorization`    | `Bearer {{BEARER_TOKEN}}`             |

#### **Query Parameters**
| **Parameter**      | **Type**   | **Description**            |
|---------------------|------------|----------------------------|
| `url`              | `string`   | The URL of the webpage to scrape. |

#### **Steps in Postman**:
1. Open Postman and create a new request.
2. Set the request type to **GET**.
3. Enter the URL:
   ```plaintext
   http://<your-deployment-url>/scrape?url=https://example.com
   ```
4. Add the `Authorization` header:
   - Key: `Authorization`
   - Value: `Bearer {{BEARER_TOKEN}}`
5. Hit **Send**.

#### **Response Example**
- **Success (200)**:
  ```json
  {
    "status": "success",
    "headings": {
      "h1": ["Example H1 Heading"],
      "h2": ["Example H2 Subheading"]
    },
    "links_from_tags": [
      {"text": "Example Link", "href": "https://example.com"}
    ],
    "links_from_content": [
      "https://example.com"
    ],
    "images": [
      {"src": "https://example.com/image.jpg", "alt": "Example Image"}
    ],
    "metadata": {
      "description": "Example description",
      "og:title": "Example Page"
    },
    "content": "Full content of the page."
  }
  ```
- **Error Responses**:
  | **Status Code** | **Description**                 | **Example Response**                                                      |
  |------------------|---------------------------------|----------------------------------------------------------------------------|
  | `400`           | Missing `url` parameter        | `{ "status": "error", "error": "URL parameter is required" }`             |
  | `401`           | Unauthorized                   | `{ "status": "error", "error": "Unauthorized" }`                          |
  | `429`           | Request limit reached          | `{ "status": "error", "error": "Request limit reached" }`                 |
  | `500`           | Internal server error          | `{ "status": "error", "error": "Error fetching website", "details": "<details>" }` |

---

## **Collection for Postman**

### **Steps to Import [Postman Collection](https://chatgpt.com/?temporary-chat=true#)**:
1. Download the collection JSON file from the repository: [Postman Collection](#).
2. Open Postman and click on **Import**.
3. Upload the JSON file to import the collection.
4. The collection includes:
   - Pre-configured `GET /scrape` request.
   - Environment variable placeholder for `BEARER_TOKEN`.

---

## **Notes**
1. Ensure that the provided `url` parameter is publicly accessible and does not require authentication.
2. The API is rate-limited to **100 requests per hour**. If you exceed this limit, you will receive a `429` response.
