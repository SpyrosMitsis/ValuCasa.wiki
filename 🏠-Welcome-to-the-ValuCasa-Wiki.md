<html>
<body>

<p data-start="241" data-end="526" class=""><strong data-start="241" data-end="253">ValuCasa</strong> is an open-source web application that leverages real-time housing market data to provide <strong data-start="344" data-end="379">accurate home value estimations</strong>. Designed for home sellers, ValuCasa makes it easy to get a data-backed pricing suggestion based on current market trends and comparable listings.</p>
<hr data-start="528" data-end="531" class="">
<h3 data-start="533" data-end="562" class="">🚀 What Does ValuCasa Do?</h3>
<ul data-start="564" data-end="925">
<li data-start="564" data-end="627" class="">
<p data-start="566" data-end="627" class="">🧠 Uses <strong data-start="574" data-end="601">machine learning models</strong> to predict housing prices</p>
</li>
<li data-start="628" data-end="691" class="">
<p data-start="630" data-end="691" class="">🔍 Performs <strong data-start="642" data-end="658">web scraping</strong> to collect live real estate data</p>
</li>
<li data-start="692" data-end="761" class="">
<p data-start="694" data-end="761" class="">⚙️ Offers a <strong data-start="706" data-end="725">FastAPI backend</strong>, complete with a <code data-start="743" data-end="752">predict</code> endpoint</p>
</li>
<li data-start="762" data-end="835" class="">
<p data-start="764" data-end="835" class="">🐳 Runs the backend in a <strong data-start="789" data-end="815">Dockerized environment</strong> for easy deployment</p>
</li>
<li data-start="836" data-end="925" class="">
<p data-start="838" data-end="925" class="">💻 Provides a user-friendly interface for non-technical users (coming soon)</p>
</li>
</ul>
<hr data-start="927" data-end="930" class="">
<h3 data-start="932" data-end="959" class="">🧩 Repository Structure</h3>
<div class="overflow-x-auto contain-inline-size">

`Folder/File` | Description

`notebooks/` | Contains Jupyter Notebooks with ML experiments and training

`backend/` | FastAPI backend implementation

`backend/Dockerfile` | Docker config for backend deployment

`contributing.md` | Guidelines for contributing

`README.md` | Project overview and quickstart guide

</div>
<hr data-start="1491" data-end="1494" class="">
<h3 data-start="1496" data-end="1515" class="">🧪 How It Works</h3>
<ol data-start="1517" data-end="1833">
<li data-start="1517" data-end="1594" class="">
<p data-start="1520" data-end="1594" class=""><strong data-start="1520" data-end="1535">User Inputs</strong>: The user provides property details (location, size, etc.)</p>
</li>
<li data-start="1595" data-end="1687" class="">
<p data-start="1598" data-end="1687" class=""><strong data-start="1598" data-end="1617">Data Collection</strong>: ValuCasa scrapes up-to-date listings from online real estate sources</p>
</li>
<li data-start="1688" data-end="1761" class="">
<p data-start="1691" data-end="1761" class=""><strong data-start="1691" data-end="1705">Prediction</strong>: The trained ML model analyzes the input + scraped data</p>
</li>
<li data-start="1762" data-end="1833" class="">
<p data-start="1765" data-end="1833" class=""><strong data-start="1765" data-end="1775">Output</strong>: A recommended, competitive price is returned via the API</p>
</li>
</ol>
<hr data-start="1835" data-end="1838" class="">
<h3 data-start="1840" data-end="1854" class="">👥 Authors</h3>
<ul data-start="1856" data-end="1998">
<li data-start="1856" data-end="1908" class="">
<p data-start="1858" data-end="1908" class=""><a data-start="1858" data-end="1906" rel="noopener" target="_new" class="" href="https://github.com/SpyrosMitsis">@SpyrosMitsis</a></p>
</li>
<li data-start="1909" data-end="1953" class="">
<p data-start="1911" data-end="1953" class=""><a data-start="1911" data-end="1951" rel="noopener" target="_new" class="" href="https://github.com/KriKri04">@KriKri04</a></p>
</li>
<li data-start="1954" data-end="1998" class="">
<p data-start="1956" data-end="1998" class=""><a data-start="1956" data-end="1996" rel="noopener" target="_new" class="" href="https://github.com/XarisTrp">@XarisTrp</a></p>
</li>
</ul>
<hr data-start="2000" data-end="2003" class="">
<h3 data-start="2005" data-end="2031" class="">💬 Want to Contribute?</h3>
<p data-start="2033" data-end="2219" class="">We’d love your help improving ValuCasa!<br data-start="2072" data-end="2075">
See our <a data-start="2083" data-end="2138" class="cursor-pointer" rel="noopener">Contributing Guidelines</a> and be sure to check out the <a data-start="2168" data-end="2218" class="cursor-pointer" rel="noopener">Code of Conduct</a>.</p>
<hr data-start="2221" data-end="2224" class="">
<h2 data-start="2226" data-end="2253" class="">🗂️ Suggested Wiki Pages</h2>
<p data-start="2255" data-end="2297" class="">You can create additional wiki pages like:</p>
<ul data-start="2299" data-end="2664">
<li data-start="2299" data-end="2386" class="">
<p data-start="2301" data-end="2386" class=""><strong data-start="2301" data-end="2320">Getting Started</strong> – Setup instructions for local development (Jupyter, Docker, API)</p>
</li>
<li data-start="2387" data-end="2463" class="">
<p data-start="2389" data-end="2463" class=""><strong data-start="2389" data-end="2406">API Reference</strong> – Detailed docs for FastAPI endpoints (e.g., <code data-start="2452" data-end="2462">/predict</code>)</p>
</li>
<li data-start="2464" data-end="2547" class="">
<p data-start="2466" data-end="2547" class=""><strong data-start="2466" data-end="2483">Model Details</strong> – Description of the ML model, features used, training approach</p>
</li>
<li data-start="2548" data-end="2608" class="">
<p data-start="2550" data-end="2608" class=""><strong data-start="2550" data-end="2566">Data Sources</strong> – Info about what and how data is scraped</p>
</li>
<li data-start="2609" data-end="2664" class="">
<p data-start="2611" data-end="2664" class=""><strong data-start="2611" data-end="2631">Deployment Guide</strong> – Docker usage, production setup</p></li></ul><!--EndFragment-->
</body>
</html>🏠 Welcome to the ValuCasa Wiki
ValuCasa is an open-source web application that leverages real-time housing market data to provide accurate home value estimations. Designed for home sellers, ValuCasa makes it easy to get a data-backed pricing suggestion based on current market trends and comparable listings.

🚀 What Does ValuCasa Do?
🧠 Uses machine learning models to predict housing prices

🔍 Performs web scraping to collect live real estate data

⚙️ Offers a FastAPI backend, complete with a predict endpoint

🐳 Runs the backend in a Dockerized environment for easy deployment

💻 Provides a user-friendly interface for non-technical users (coming soon or planned?)

🧩 Repository Structure
Folder/File	Description
notebooks/	Contains Jupyter Notebooks with ML experiments and training
backend/	FastAPI backend implementation
Dockerfile	Docker config for backend deployment
contributing.md	Guidelines for contributing
README.md	Project overview and quickstart guide
🧪 How It Works
User Inputs: The user provides property details (location, size, etc.)

Data Collection: ValuCasa scrapes up-to-date listings from online real estate sources

Prediction: The trained ML model analyzes the input + scraped data

Output: A recommended, competitive price is returned via the API

👥 Authors

[@SpyrosMitsis](https://github.com/SpyrosMitsis)

[@KriKri04](https://github.com/KriKri04)

[@XarisTrp](https://github.com/XarisTrp)

💬 Want to Contribute?
We’d love your help improving ValuCasa!
See our Contributing Guidelines and be sure to check out the Code of Conduct.