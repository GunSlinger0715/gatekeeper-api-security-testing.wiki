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
<!--StartFragment--><h2 data-section-id="hwjzgi" data-start="801" data-end="819"> <html>
<body>
<!--StartFragment--><h2 data-section-id="hwjzgi" data-start="836" data-end="854">📦 Installation</h2>
<h3 data-section-id="1g9upm6" data-start="856" data-end="883">📥 Clone the Repository</h3>
<pre class="overflow-visible! px-0!" data-start="885" data-end="980"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼl">git</span><span> clone https://github.com/your-repo/project-gatekeeper.git</span><br><span class="ͼl">cd</span><span> project-gatekeeper</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="982" data-end="985">
<h3 data-section-id="1t6q7hx" data-start="987" data-end="1014">📦 Install Dependencies</h3>
<pre class="overflow-visible! px-0!" data-start="1016" data-end="1059"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>pip install </span><span class="ͼn">-r</span><span> requirements.txt</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="1061" data-end="1064">
<h2 data-section-id="1crgzkc" data-start="1066" data-end="1097">🌐 Environment Configuration</h2>
<h3 data-section-id="lorrv" data-start="1099" data-end="1128">🔹 Required Configuration</h3>
<p data-start="1130" data-end="1149">Set the target API:</p>
<pre class="overflow-visible! px-0!" data-start="1151" data-end="1200"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼg">export</span><span> </span><span class="ͼm">BASE_URL</span><span class="ͼg">=</span><span>https://dummyjson.com</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="1202" data-end="1205">
<h3 data-section-id="1bdfiwz" data-start="1207" data-end="1247">🔹 Optional Configuration (Advanced)</h3>
<pre class="overflow-visible! px-0!" data-start="1249" data-end="1371"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼg">export</span><span> </span><span class="ͼm">TIMEOUT</span><span class="ͼg">=</span><span class="ͼj">10</span><br><span class="ͼg">export</span><span> </span><span class="ͼm">ENABLE_HEADER_CHECKS</span><span class="ͼg">=</span><span class="ͼj">true</span><br><span class="ͼg">export</span><span> </span><span class="ͼm">ENABLE_TOKEN_ANALYSIS</span><span class="ͼg">=</span><span class="ͼj">true</span><br><span class="ͼg">export</span><span> </span><span class="ͼm">OUTPUT_FORMAT</span><span class="ͼg">=</span><span>json</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="1373" data-end="1442">💡 These options allow customization of analysis behavior and output.</p>
<hr data-start="1444" data-end="1447">
<h2 data-section-id="vtn2et" data-start="1449" data-end="1481">🧪 Running GateKeeper Locally</h2>
<pre class="overflow-visible! px-0!" data-start="1483" data-end="1511"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>pytest tests/ </span><span class="ͼn">-v</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="1513" data-end="1516">
<h2 data-section-id="1qvjqwv" data-start="1518" data-end="1553">🔍 What Happens During Execution</h2>
<p data-start="1555" data-end="1571">GateKeeper will:</p>
<ul data-start="1573" data-end="1840">
<li data-section-id="1c1aae8" data-start="1573" data-end="1612">
Send requests to the configured API
</li>
<li data-section-id="1540734" data-start="1613" data-end="1738">
Analyze responses for:
<ul data-start="1640" data-end="1738">
<li data-section-id="1pt255z" data-start="1640" data-end="1667">
Sensitive data exposure
</li>
<li data-section-id="lvjhws" data-start="1670" data-end="1689">
Token anomalies
</li>
<li data-section-id="ef612q" data-start="1692" data-end="1712">
Security headers
</li>
<li data-section-id="7rti5g" data-start="1715" data-end="1738">
Information leakage
</li>
</ul>
</li>
<li data-section-id="2e59mv" data-start="1739" data-end="1840">
Generate:
<ul data-start="1753" data-end="1840">
<li data-section-id="1g4wpmy" data-start="1753" data-end="1784">
Color-coded terminal output
</li>
<li data-section-id="1hl7gay" data-start="1787" data-end="1811">
Risk scoring summary
</li>
<li data-section-id="yy7g8h" data-start="1814" data-end="1840">
JSON report (optional)
</li>
</ul>
</li>
</ul>
<hr data-start="1842" data-end="1845">
<h2 data-section-id="pdf0hv" data-start="1847" data-end="1869">📌 Example Test Run</h2>
<pre class="overflow-visible! px-0!" data-start="1871" data-end="1954"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼg">export</span><span> </span><span class="ͼm">BASE_URL</span><span class="ͼg">=</span><span>https://dummyjson.com</span><br><span>pytest tests/test_api_security.py</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="1956" data-end="1959">
<h3 data-section-id="afxxla" data-start="1961" data-end="1983">📡 Endpoint Tested</h3>
<pre class="overflow-visible! px-0!" data-start="1985" data-end="2009"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>GET /users/1</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="2011" data-end="2014">
<h2 data-section-id="bvnf40" data-start="2016" data-end="2038">📊 Output Artifacts</h2>
<p data-start="2040" data-end="2056">After execution:</p>
<ul data-start="2058" data-end="2149">
<li data-section-id="1x5c7c2" data-start="2058" data-end="2100">
📄 Terminal Report (real-time results)
</li>
<li data-section-id="1gqy79d" data-start="2101" data-end="2149">
📁 JSON Report (for automation and auditing)
</li>
</ul>
<hr data-start="2151" data-end="2154">
<h3 data-section-id="77qgsp" data-start="2156" data-end="2187">📁 Example Report Structure</h3>
<pre class="overflow-visible! px-0!" data-start="2189" data-end="2236"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>reports/</span><br><span>└── gatekeeper_report.json</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="2238" data-end="2241">
<h2 data-section-id="1ft51hc" data-start="2243" data-end="2266">🔄 CI/CD Integration</h2>
<p data-start="2268" data-end="2368">GateKeeper can be integrated into CI/CD pipelines to enforce <strong data-start="2329" data-end="2367">pre-deployment security validation</strong>.</p>
<hr data-start="2370" data-end="2373">
<h3 data-section-id="1hmdww" data-start="2375" data-end="2404">⚙️ GitHub Actions Example</h3>
<pre class="overflow-visible! px-0!" data-start="2406" data-end="2898"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>name: GateKeeper Scan</span><br><br><span>on: [push]</span><br><br><span>jobs:</span><br><span>  security-test:</span><br><span>    runs-on: ubuntu-latest</span><br><br><span>    steps:</span><br><span>      - name: Checkout Repository</span><br><span>        uses: actions/checkout@v3</span><br><br><span>      - name: Set Up Python</span><br><span>        uses: actions/setup-python@v4</span><br><span>        with:</span><br><span>          python-version: </span><span class="ͼk">'3.11'</span><br><br><span>      - name: Install Dependencies</span><br><span>        run: pip install -r requirements.txt</span><br><br><span>      - name: Run GateKeeper Tests</span><br><span>        env:</span><br><span>          BASE_URL: https://dummyjson.com</span><br><span>        run: pytest tests/ -v</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="2900" data-end="2903">
<h2 data-section-id="1b5tdv" data-start="2905" data-end="2949">🚦 Deployment Gate (Security Enforcement)</h2>
<p data-start="2951" data-end="3038">GateKeeper can be configured to <strong data-start="2983" data-end="3004">block deployments</strong> when critical risks are detected.</p>
<hr data-start="3040" data-end="3043">
<h3 data-section-id="1p9w0z1" data-start="3045" data-end="3065">🔐 Example Logic</h3>
<pre class="overflow-visible! px-0!" data-start="3067" data-end="3171"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼg">if</span><span> </span><span class="ͼm">risk_score</span><span> </span><span class="ͼg">&gt;=</span><span> </span><span class="ͼj">75</span><span>:</span><br><span>    </span><span class="ͼm">print</span><span>(</span><span class="ͼk">"CRITICAL RISK DETECTED - BLOCKING DEPLOYMENT"</span><span>)</span><br><span>    </span><span class="ͼm">exit</span><span>(</span><span class="ͼj">1</span><span>)</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="3173" data-end="3176">
<h2 data-section-id="cwj7at" data-start="3178" data-end="3199">📊 Risk Thresholds</h2>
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