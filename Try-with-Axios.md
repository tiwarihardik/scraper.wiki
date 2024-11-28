<html>
<body>
<!--StartFragment--><html><head></head><body><h3><strong>Using Axios to Interact with the Web Scraper API</strong></h3>
<p>This guide provides a step-by-step explanation for using <strong>Axios</strong>, a promise-based HTTP client for JavaScript, to interact with the Web Scraper API.</p>
<hr>
<h2><strong>Axios Installation</strong></h2>
<p>First, install Axios in your project:</p>
<pre><code class="language-bash">npm install axios
</code></pre>
<hr>
<h2><strong>API Endpoints</strong></h2>
<h3><strong>1. Scrape Website</strong></h3>
<p><strong>Description</strong>: Extracts structured information from the specified webpage URL.</p>
<h4><strong>Request</strong></h4>
<ul>
<li><strong>Method</strong>: <code inline="">GET</code></li>
<li><strong>Endpoint</strong>: <code inline="">/scrape</code></li>
<li><strong>Base URL</strong>: <code inline="">http://&lt;your-deployment-url&gt;</code></li>
</ul>
<h4><strong>Headers</strong></h4>

Key | Value
-- | --
Authorization | Bearer <your-token>


<hr>
<h2><strong>Tips</strong></h2>
<ol>
<li>
<p><strong>Handle Errors Gracefully</strong>:</p>
<ul>
<li>Use <code inline="">try-catch</code> blocks to handle errors.</li>
<li>Check <code inline="">error.response</code> for API-specific errors.</li>
</ul>
</li>
<li>
<p><strong>Environment Variables</strong>:</p>
<ul>
<li>Store sensitive data (like the Bearer Token) in <code inline="">.env</code> files.</li>
<li>Use libraries like <code inline="">dotenv</code> to load environment variables:
<pre><code class="language-bash">npm install dotenv
</code></pre>
Then in your code:
<pre><code class="language-javascript">require('dotenv').config();
const BEARER_TOKEN = process.env.BEARER_TOKEN;
</code></pre>
</li>
</ul>
</li>
<li>
<p><strong>Rate Limit</strong>:</p>
<ul>
<li>The API is rate-limited to <strong>100 requests per hour</strong>. If you exceed this limit, you will receive a <code inline="">429</code> error.</li>
</ul>
</li>
<li>
<p><strong>Axios Configuration</strong>:</p>
<ul>
<li>Create a reusable Axios instance for cleaner code:
<pre><code class="language-javascript">const apiClient = axios.create({
  baseURL: 'http://&lt;your-deployment-url&gt;',
  headers: {
    Authorization: `Bearer ${BEARER_TOKEN}`,
  },
});

// Example usage
apiClient.get('/scrape', { params: { url: 'https://example.com' } })
  .then(response =&gt; console.log(response.data))
  .catch(error =&gt; console.error(error.response.data));
</code></pre>
</li>
</ul>
</li>
</ol>
<hr>
<p>This documentation provides all the details you need to integrate the Web Scraper API into your application using Axios. Let me know if you need additional examples or refinements!</p></body></html><!--EndFragment-->
</body>
</html>