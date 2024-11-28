Here is a Python example using the `requests` library to interact with the Web Scraper API:

---

### **Python Script**

```python
import requests

# API Configuration
API_URL = "https://your-api-url.com/scrape"  # Replace with your API URL
BEARER_TOKEN = "your-bearer-token"           # Replace with your bearer token

# Function to scrape a website
def scrape_website(url):
    headers = {
        "Authorization": f"Bearer {BEARER_TOKEN}"
    }
    params = {
        "url": url
    }

    try:
        # Sending GET request to the API
        response = requests.get(API_URL, headers=headers, params=params)
        response.raise_for_status()  # Raise an HTTPError for bad responses (4xx or 5xx)

        # Parse JSON response
        data = response.json()
        return data

    except requests.exceptions.HTTPError as http_err:
        return {"status": "error", "message": f"HTTP error occurred: {http_err}"}
    except requests.exceptions.RequestException as req_err:
        return {"status": "error", "message": f"Request error occurred: {req_err}"}
    except Exception as e:
        return {"status": "error", "message": f"An unexpected error occurred: {e}"}

# Main function to demonstrate the scraper
if __name__ == "__main__":
    # URL to scrape
    url_to_scrape = "https://example.com"  # Replace with the target website URL

    print(f"Scraping URL: {url_to_scrape}")
    result = scrape_website(url_to_scrape)

    # Print the results
    if result.get("status") == "success":
        print("Scraping Successful!")
        print("Scraped Data:")
        print(result)
    else:
        print("An error occurred while scraping:")
        print(result)
```

---

### **How It Works**
1. **Configuration**:
   - Replace `API_URL` with the URL of your deployed Web Scraper API.
   - Set `BEARER_TOKEN` to your API's token.
2. **Headers and Parameters**:
   - The `Authorization` header includes the Bearer Token for API authentication.
   - The target website URL is passed as a query parameter (`url`).
3. **Response Handling**:
   - If the request is successful (`200 OK`), the JSON response is parsed and displayed.
   - If an error occurs, the script handles it gracefully and prints the error message.

---

### **Example Output**

#### Success Case:
If the scrape is successful:
```plaintext
Scraping URL: https://example.com
Scraping Successful!
Scraped Data:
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

#### Error Case:
If an error occurs:
```plaintext
Scraping URL: https://example.com
An error occurred while scraping:
{'status': 'error', 'message': 'HTTP error occurred: 401 Client Error: Unauthorized for url'}
```

---

### **How to Run**
1. Save this script as `scraper.py`.
2. Run the script using Python:
   ```bash
   python scraper.py
   ```

---

### **Dependencies**
Ensure the `requests` library is installed:
```bash
pip install requests
```

This script is a great way to quickly test or integrate the Web Scraper API into a Python project.