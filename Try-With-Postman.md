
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