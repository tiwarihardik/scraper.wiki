Here’s an example of how to fetch data from your Web Scraper API using **Vanilla JavaScript** and display it in a web page:

---

### **HTML + JavaScript Example**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Web Scraper API Example</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 20px;
    }
    pre {
      background-color: #f4f4f4;
      padding: 10px;
      border-radius: 5px;
    }
    .loading {
      color: blue;
      font-weight: bold;
    }
    .error {
      color: red;
      font-weight: bold;
    }
  </style>
</head>
<body>
  <h1>Web Scraper API Example</h1>
  <form id="scrapeForm">
    <label for="url">Enter URL to Scrape:</label><br>
    <input type="text" id="url" name="url" placeholder="https://example.com" required>
    <button type="submit">Scrape</button>
  </form>

  <div id="result">
    <p class="loading" style="display: none;">Loading...</p>
    <p class="error" style="display: none;"></p>
    <pre id="output" style="display: none;"></pre>
  </div>

  <script>
    document.getElementById('scrapeForm').addEventListener('submit', async function (e) {
      e.preventDefault(); // Prevent form submission
      const urlInput = document.getElementById('url').value;
      const resultDiv = document.getElementById('result');
      const loadingText = document.querySelector('.loading');
      const errorText = document.querySelector('.error');
      const outputPre = document.getElementById('output');

      // Clear previous states
      loadingText.style.display = 'none';
      errorText.style.display = 'none';
      outputPre.style.display = 'none';

      // Show loading
      loadingText.style.display = 'block';

      const apiUrl = `https://your-api-url.com/scrape?url=${encodeURIComponent(urlInput)}`;
      const bearerToken = 'your-bearer-token'; // Replace with your token

      try {
        const response = await fetch(apiUrl, {
          method: 'GET',
          headers: {
            Authorization: `Bearer ${bearerToken}`,
          },
        });

        if (!response.ok) {
          throw new Error(`HTTP error! Status: ${response.status}`);
        }

        const data = await response.json();

        // Hide loading and display data
        loadingText.style.display = 'none';
        outputPre.style.display = 'block';
        outputPre.textContent = JSON.stringify(data, null, 2);
      } catch (error) {
        // Hide loading and display error
        loadingText.style.display = 'none';
        errorText.style.display = 'block';
        errorText.textContent = `Error: ${error.message}`;
      }
    });
  </script>
</body>
</html>
```

---

### **How It Works**
1. **HTML Form**: The user inputs a URL to scrape in the text field and clicks "Scrape."
2. **JavaScript Fetch**:
   - The `fetch` API sends a GET request to the `/scrape` endpoint with the URL query parameter.
   - It includes the `Authorization` header with the bearer token.
3. **Loading State**:
   - Displays a "Loading..." message while waiting for the API response.
4. **Response Handling**:
   - If successful, it displays the scraped data in a `<pre>` tag (formatted as JSON).
   - If an error occurs, it shows the error message.

---

### **How to Run This**
1. Save this code as an `.html` file (e.g., `index.html`).
2. Open the file in any browser.
3. Enter a URL to scrape and click "Scrape."

---

### **Sample Output**
If the API response is successful, the `output` section will show:

```json
{
  "status": "success",
  "headings": {
    "h1": ["Welcome to Example"],
    "h2": ["About Us", "Contact"]
  },
  "links_from_tags": [
    {"text": "Learn More", "href": "https://example.com/learn-more"}
  ],
  "images": [
    {"src": "https://example.com/logo.png", "alt": "Example Logo"}
  ],
  "metadata": {
    "description": "Example website description.",
    "og:title": "Example Page"
  },
  "content": "Welcome to the Example site. This is a demo."
}
```

---

This setup is simple and requires no additional frameworks, making it perfect for quick testing or small-scale projects!