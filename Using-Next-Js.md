Here's an example of how to use **Next.js** to fetch data from the Web Scraper API using both `getServerSideProps` (server-side fetching) and `fetch` in a client component.

---

### **Server-Side Fetching with `getServerSideProps`**

```javascript
// pages/index.js

export async function getServerSideProps() {
  const urlToScrape = "https://example.com";
  const apiUrl = `https://your-api-url.com/scrape?url=${encodeURIComponent(urlToScrape)}`;
  const bearerToken = "your-bearer-token";

  const response = await fetch(apiUrl, {
    method: "GET",
    headers: {
      Authorization: `Bearer ${bearerToken}`,
    },
  });

  const data = await response.json();

  return {
    props: {
      scrapedData: data,
    },
  };
}

export default function Home({ scrapedData }) {
  return (
    <div>
      <h1>Web Scraper API Example</h1>
      <h2>Scraped Data:</h2>
      <pre>{JSON.stringify(scrapedData, null, 2)}</pre>
    </div>
  );
}
```

### **Key Points for Server-Side Fetching:**
1. **`getServerSideProps`**: Fetches the data on the server for every request.
2. **Authorization Header**: Pass your bearer token securely in the `headers` option.
3. **Dynamic URL**: Adjust `urlToScrape` as needed.

---

### **Client-Side Fetching with `useEffect`**

```javascript
// pages/client-fetch.js
import { useState, useEffect } from "react";

export default function ClientFetch() {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const fetchData = async () => {
      const urlToScrape = "https://example.com";
      const apiUrl = `https://your-api-url.com/scrape?url=${encodeURIComponent(urlToScrape)}`;
      const bearerToken = "your-bearer-token";

      try {
        const response = await fetch(apiUrl, {
          method: "GET",
          headers: {
            Authorization: `Bearer ${bearerToken}`,
          },
        });

        if (!response.ok) {
          throw new Error(`HTTP error! Status: ${response.status}`);
        }

        const result = await response.json();
        setData(result);
      } catch (err) {
        setError(err.message);
      } finally {
        setLoading(false);
      }
    };

    fetchData();
  }, []);

  if (loading) return <p>Loading...</p>;
  if (error) return <p>Error: {error}</p>;

  return (
    <div>
      <h1>Web Scraper API - Client Fetch</h1>
      <pre>{JSON.stringify(data, null, 2)}</pre>
    </div>
  );
}
```

---

### **Key Points for Client-Side Fetching:**
1. **`useEffect`**: Executes the API call after the component mounts.
2. **Error Handling**: Displays an error message if the request fails.
3. **State Management**: Manages loading, error, and data states using `useState`.

---

### **Example API Response**
Both examples will render something like this (formatted JSON response from the API):

```json
{
  "status": "success",
  "headings": {
    "h1": ["Welcome to Example"],
    "h2": ["Learn More", "Contact Us"]
  },
  "links_from_tags": [
    {"text": "Learn More", "href": "https://example.com/learn-more"}
  ],
  "images": [
    {"src": "https://example.com/logo.png", "alt": "Example Logo"}
  ],
  "metadata": {
    "description": "This is an example webpage.",
    "og:title": "Example Page"
  },
  "content": "Welcome to Example. This is an example website."
}
```

---

### **How to Use in Next.js:**
1. **Install Dependencies**: Ensure you have your API URL and bearer token ready.
2. **Dynamic Scraping**: Replace `https://example.com` with the desired URL to scrape dynamically.
3. **Deploy**: Deploy your Next.js app on platforms like Vercel, Netlify, or any Node.js hosting provider.

This approach ensures that you can fetch and display scraped data seamlessly in your Next.js app!