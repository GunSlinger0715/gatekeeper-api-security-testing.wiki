<html>
<body>
<!--StartFragment--><h2 data-section-id="19eivy3" data-start="180" data-end="202">🚀 Deployment Guide</h2>
<hr data-start="204" data-end="207">
<h2 data-section-id="1602haj" data-start="209" data-end="223">🔐 Overview</h2>
<p data-start="225" data-end="348">Project GateKeeper is designed to be lightweight and easy to deploy in both <strong data-start="301" data-end="323">local environments</strong> and <strong data-start="328" data-end="347">CI/CD pipelines</strong>.</p>
<p data-start="350" data-end="370">It enables teams to:</p>
<ul data-start="371" data-end="494">
<li data-section-id="gpbsqg" data-start="371" data-end="407">
Test APIs against real endpoints
</li>
<li data-section-id="o9jz0q" data-start="408" data-end="439">
Detect security risks early
</li>
<li data-section-id="1q5w34i" data-start="440" data-end="494">
Integrate security checks into automated workflows
</li>
</ul>
<hr data-start="496" data-end="499">
<h2 data-section-id="16qpaeu" data-start="501" data-end="520">⚙️ Prerequisites</h2>
<p data-start="522" data-end="558">Before deploying GateKeeper, ensure:</p>
<ul data-start="560" data-end="635">
<li data-section-id="lxxodn" data-start="560" data-end="574">
Python 3.10+
</li>
<li data-section-id="ipzmrl" data-start="575" data-end="590">
pip installed
</li>
<li data-section-id="sgeata" data-start="591" data-end="635">
Internet access (for external API testing)
</li>
</ul>
<hr data-start="637" data-end="640">
<h2 data-section-id="hwjzgi" data-start="642" data-end="660">📦 <html>
<body>
<!--StartFragment--><h2 data-section-id="hwjzgi" data-start="801" data-end="819">📦 Installation</h2>
<h3 data-section-id="1g9upm6" data-start="821" data-end="848">📥 Clone the Repository</h3>
<pre class="overflow-visible! px-0!" data-start="850" data-end="945"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼl">git</span><span> clone https://github.com/your-repo/project-gatekeeper.git</span><br><span class="ͼl">cd</span><span> project-gatekeeper</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="947" data-end="950">
<h3 data-section-id="1t6q7hx" data-start="952" data-end="979">📦 Install Dependencies</h3>
<pre class="overflow-visible! px-0!" data-start="981" data-end="1024"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>pip install </span><span class="ͼn">-r</span><span> requirements.txt</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="1026" data-end="1029">
<h2 data-section-id="1crgzkc" data-start="1031" data-end="1062">🌐 Environment Configuration</h2>
<h3 data-section-id="lorrv" data-start="1064" data-end="1093">🔹 Required Configuration</h3>
<p data-start="1095" data-end="1114">Set the target API:</p>
<pre class="overflow-visible! px-0!" data-start="1116" data-end="1165"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼg">export</span><span> </span><span class="ͼm">BASE_URL</span><span class="ͼg">=</span><span>https://dummyjson.com</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="1167" data-end="1170">
<h3 data-section-id="1bdfiwz" data-start="1172" data-end="1212">🔹 Optional Configuration (Advanced)</h3>
<pre class="overflow-visible! px-0!" data-start="1214" data-end="1336"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼg">export</span><span> </span><span class="ͼm">TIMEOUT</span><span class="ͼg">=</span><span class="ͼj">10</span><br><span class="ͼg">export</span><span> </span><span class="ͼm">ENABLE_HEADER_CHECKS</span><span class="ͼg">=</span><span class="ͼj">true</span><br><span class="ͼg">export</span><span> </span><span class="ͼm">ENABLE_TOKEN_ANALYSIS</span><span class="ͼg">=</span><span class="ͼj">true</span><br><span class="ͼg">export</span><span> </span><span class="ͼm">OUTPUT_FORMAT</span><span class="ͼg">=</span><span>json</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="1338" data-end="1407">💡 These options allow customization of analysis behavior and output.</p>
<hr data-start="1409" data-end="1412">
<h2 data-section-id="vtn2et" data-start="1414" data-end="1446">🧪 Running GateKeeper Locally</h2>
<pre class="overflow-visible! px-0!" data-start="1448" data-end="1476"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>pytest tests/ </span><span class="ͼn">-v</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="1478" data-end="1481">
<h2 data-section-id="1qvjqwv" data-start="1483" data-end="1518">🔍 What Happens During Execution</h2>
<p data-start="1520" data-end="1536">GateKeeper will:</p>
<ul data-start="1538" data-end="1805">
<li data-section-id="1c1aae8" data-start="1538" data-end="1577">
Send requests to the configured API
</li>
<li data-section-id="1540734" data-start="1578" data-end="1703">
Analyze responses for:
<ul data-start="1605" data-end="1703">
<li data-section-id="1pt255z" data-start="1605" data-end="1632">
Sensitive data exposure
</li>
<li data-section-id="lvjhws" data-start="1635" data-end="1654">
Token anomalies
</li>
<li data-section-id="ef612q" data-start="1657" data-end="1677">
Security headers
</li>
<li data-section-id="7rti5g" data-start="1680" data-end="1703">
Information leakage
</li>
</ul>
</li>
<li data-section-id="2e59mv" data-start="1704" data-end="1805">
Generate:
<ul data-start="1718" data-end="1805">
<li data-section-id="1g4wpmy" data-start="1718" data-end="1749">
Color-coded terminal output
</li>
<li data-section-id="1hl7gay" data-start="1752" data-end="1776">
Risk scoring summary
</li>
<li data-section-id="yy7g8h" data-start="1779" data-end="1805">
JSON report (optional)
</li>
</ul>
</li>
</ul>
<hr data-start="1807" data-end="1810">
<h2 data-section-id="pdf0hv" data-start="1812" data-end="1834">📌 Example Test Run</h2>
<pre class="overflow-visible! px-0!" data-start="1836" data-end="1919"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼg">export</span><span> </span><span class="ͼm">BASE_URL</span><span class="ͼg">=</span><span>https://dummyjson.com</span><br><span>pytest tests/test_api_security.py</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="1921" data-end="1924">
<h3 data-section-id="afxxla" data-start="1926" data-end="1948">📡 Endpoint Tested</h3>
<pre class="overflow-visible! px-0!" data-start="1950" data-end="1974"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>GET /users/1</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="1976" data-end="1979">
<h2 data-section-id="bvnf40" data-start="1981" data-end="2003">📊 Output Artifacts</h2>
<p data-start="2005" data-end="2021">After execution:</p>
<ul data-start="2023" data-end="2114">
<li data-section-id="1x5c7c2" data-start="2023" data-end="2065">
📄 Terminal Report (real-time results)
</li>
<li data-section-id="1gqy79d" data-start="2066" data-end="2114">
📁 JSON Report (for automation and auditing)
</li>
</ul>
<hr data-start="2116" data-end="2119">
<h3 data-section-id="77qgsp" data-start="2121" data-end="2152">📁 Example Report Structure</h3>
<pre class="overflow-visible! px-0!" data-start="2154" data-end="2201"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>reports/</span><br><span>└── gatekeeper_report.json</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="2203" data-end="2206">
<h2 data-section-id="1ft51hc" data-start="2208" data-end="2231">🔄 CI/CD Integration</h2>
<p data-start="2233" data-end="2333">GateKeeper can be integrated into CI/CD pipelines to enforce <strong data-start="2294" data-end="2332">pre-deployment security validation</strong>.</p>
<hr data-start="2335" data-end="2338">
<h3 data-section-id="1hmdww" data-start="2340" data-end="2369">⚙️ GitHub Actions Example</h3>
<pre class="overflow-visible! px-0!" data-start="2371" data-end="2863"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>name: GateKeeper Scan</span><br><br><span>on: [push]</span><br><br><span>jobs:</span><br><span>  security-test:</span><br><span>    runs-on: ubuntu-latest</span><br><br><span>    steps:</span><br><span>      - name: Checkout Repository</span><br><span>        uses: actions/checkout@v3</span><br><br><span>      - name: Set Up Python</span><br><span>        uses: actions/setup-python@v4</span><br><span>        with:</span><br><span>          python-version: </span><span class="ͼk">'3.11'</span><br><br><span>      - name: Install Dependencies</span><br><span>        run: pip install -r requirements.txt</span><br><br><span>      - name: Run GateKeeper Tests</span><br><span>        env:</span><br><span>          BASE_URL: https://dummyjson.com</span><br><span>        run: pytest tests/ -v</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="2865" data-end="2868">
<h2 data-section-id="1b5tdv" data-start="2870" data-end="2914">🚦 Deployment Gate (Security Enforcement)</h2>
<p data-start="2916" data-end="3003">GateKeeper can be configured to <strong data-start="2948" data-end="2969">block deployments</strong> when critical risks are detected.</p>
<hr data-start="3005" data-end="3008">
<h3 data-section-id="1p9w0z1" data-start="3010" data-end="3030">🔐 Example Logic</h3>
<pre class="overflow-visible! px-0!" data-start="3032" data-end="3136"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼg">if</span><span> </span><span class="ͼm">risk_score</span><span> </span><span class="ͼg">&gt;=</span><span> </span><span class="ͼj">75</span><span>:</span><br><span>    </span><span class="ͼm">print</span><span>(</span><span class="ͼk">"CRITICAL RISK DETECTED - BLOCKING DEPLOYMENT"</span><span>)</span><br><span>    </span><span class="ͼm">exit</span><span>(</span><span class="ͼj">1</span><span>)</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="3138" data-end="3141">
<h2 data-section-id="cwj7at" data-start="3143" data-end="3164">📊 Risk Thresholds</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Score Range | Risk Level | Action
-- | -- | --
0–25 | LOW | Allow
26–50 | MEDIUM | Review
51–75 | HIGH | Warning
76+ | CRITICAL | Block Deployment

</div></div><!--EndFragment-->
</body>
</html>