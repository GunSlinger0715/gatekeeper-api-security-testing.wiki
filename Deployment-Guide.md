<html>
<body>
<!--StartFragment--><h2 data-section-id="19eivy3" data-start="446" data-end="468">🚀 Deployment Guide</h2>
<hr data-start="470" data-end="473">
<h2 data-section-id="1602haj" data-start="475" data-end="489">🔐 Overview</h2>
<p data-start="491" data-end="614">Project GateKeeper is designed to be lightweight and easy to deploy in both <strong data-start="567" data-end="589">local environments</strong> and <strong data-start="594" data-end="613">CI/CD pipelines</strong>.</p>
<p data-start="616" data-end="636">It enables teams to:</p>
<ul data-start="638" data-end="761">
<li data-section-id="gpbsqg" data-start="638" data-end="674">
Test APIs against real endpoints
</li>
<li data-section-id="o9jz0q" data-start="675" data-end="706">
Detect security risks early
</li>
<li data-section-id="1q5w34i" data-start="707" data-end="761">
Integrate security checks into automated workflows
</li>
</ul>
---

## 🔄 Deployment & Execution Flow
[ Developer / QA ]
        ↓
 Run GateKeeper (pytest)
        ↓
 Send API Request → BASE_URL
        ↓
 Receive API Response
        ↓
 ┌─────────────────────────────┐
 │ Detection Engine            │
 │ - Sensitive Data Detection  │
 │ - Token Analysis            │
 │ - Header Validation         │
 │ - Info Leakage Detection    │
 └─────────────────────────────┘
        ↓
 Risk Scoring Engine
        ↓
 ┌─────────────────────────────┐
 │ Output                      │
 │ - Terminal Report           │
 │ - JSON Report               │
 └─────────────────────────────┘
        ↓
 CI/CD Decision (Optional)
        ↓
 ✔ Pass  |  ❌ Block Deployment
<hr data-start="763" data-end="766">
<h2 data-section-id="16qpaeu" data-start="768" data-end="787">⚙️ Prerequisites</h2>
<p data-start="789" data-end="825">Before deploying GateKeeper, ensure:</p>
<ul data-start="827" data-end="908">
<li data-section-id="t5w1pn" data-start="827" data-end="843">
Python 3.10+
</li>
<li data-section-id="2bjwn5" data-start="844" data-end="861">
pip installed
</li>
<li data-section-id="ijh5mm" data-start="862" data-end="908">
Internet access (for external API testing)
</li>
</ul>
<hr data-start="910" data-end="913">
<h2 data-section-id="hwjzgi" data-start="915" data-end="933">📦 Installation</h2>
<h3 data-section-id="1g9upm6" data-start="935" data-end="962">📥 Clone the Repository</h3>
<pre class="overflow-visible! px-0!" data-start="964" data-end="1059"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼl">git</span><span> clone https://github.com/your-repo/project-gatekeeper.git</span><br><span class="ͼl">cd</span><span> project-gatekeeper</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="1061" data-end="1064">
<h3 data-section-id="1t6q7hx" data-start="1066" data-end="1093">📦 Install Dependencies</h3>
<pre class="overflow-visible! px-0!" data-start="1095" data-end="1138"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>pip install </span><span class="ͼn">-r</span><span> requirements.txt</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="1140" data-end="1143">
<h2 data-section-id="1crgzkc" data-start="1145" data-end="1176">🌐 Environment Configuration</h2>
<h3 data-section-id="lorrv" data-start="1178" data-end="1207">🔹 Required Configuration</h3>
<p data-start="1209" data-end="1228">Set the target API:</p>
<pre class="overflow-visible! px-0!" data-start="1230" data-end="1279"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼg">export</span><span> </span><span class="ͼm">BASE_URL</span><span class="ͼg">=</span><span>https://dummyjson.com</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="1281" data-end="1284">
<h3 data-section-id="1bdfiwz" data-start="1286" data-end="1326">🔹 Optional Configuration (Advanced)</h3>
<pre class="overflow-visible! px-0!" data-start="1328" data-end="1450"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼg">export</span><span> </span><span class="ͼm">TIMEOUT</span><span class="ͼg">=</span><span class="ͼj">10</span><br><span class="ͼg">export</span><span> </span><span class="ͼm">ENABLE_HEADER_CHECKS</span><span class="ͼg">=</span><span class="ͼj">true</span><br><span class="ͼg">export</span><span> </span><span class="ͼm">ENABLE_TOKEN_ANALYSIS</span><span class="ͼg">=</span><span class="ͼj">true</span><br><span class="ͼg">export</span><span> </span><span class="ͼm">OUTPUT_FORMAT</span><span class="ͼg">=</span><span>json</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="1452" data-end="1521">💡 These options allow customization of analysis behavior and output.</p>
<hr data-start="1523" data-end="1526">
<h2 data-section-id="vtn2et" data-start="1528" data-end="1560">🧪 Running GateKeeper Locally</h2>
<pre class="overflow-visible! px-0!" data-start="1562" data-end="1590"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>pytest tests/ </span><span class="ͼn">-v</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="1592" data-end="1595">
<h2 data-section-id="1qvjqwv" data-start="1597" data-end="1632">🔍 What Happens During Execution</h2>
<p data-start="1634" data-end="1650">GateKeeper will:</p>
<ul data-start="1652" data-end="1919">
<li data-section-id="1c1aae8" data-start="1652" data-end="1691">
Send requests to the configured API
</li>
<li data-section-id="1540734" data-start="1692" data-end="1817">
Analyze responses for:
<ul data-start="1719" data-end="1817">
<li data-section-id="1pt255z" data-start="1719" data-end="1746">
Sensitive data exposure
</li>
<li data-section-id="lvjhws" data-start="1749" data-end="1768">
Token anomalies
</li>
<li data-section-id="ef612q" data-start="1771" data-end="1791">
Security headers
</li>
<li data-section-id="7rti5g" data-start="1794" data-end="1817">
Information leakage
</li>
</ul>
</li>
<li data-section-id="2e59mv" data-start="1818" data-end="1919">
Generate:
<ul data-start="1832" data-end="1919">
<li data-section-id="1g4wpmy" data-start="1832" data-end="1863">
Color-coded terminal output
</li>
<li data-section-id="1hl7gay" data-start="1866" data-end="1890">
Risk scoring summary
</li>
<li data-section-id="yy7g8h" data-start="1893" data-end="1919">
JSON report (optional)
</li>
</ul>
</li>
</ul>
<hr data-start="1921" data-end="1924">
<h2 data-section-id="pdf0hv" data-start="1926" data-end="1948">📌 Example Test Run</h2>
<p data-start="1950" data-end="1984">Run GateKeeper against a live API:</p>
<pre class="overflow-visible! px-0!" data-start="1986" data-end="2069"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼg">export</span><span> </span><span class="ͼm">BASE_URL</span><span class="ͼg">=</span><span>https://dummyjson.com</span><br><span>pytest tests/test_api_security.py</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="2071" data-end="2074">
<h3 data-section-id="afxxla" data-start="2076" data-end="2098">📡 Endpoint Tested</h3>
<p data-start="2100" data-end="2114"><code data-start="2100" data-end="2114">GET /users/1</code></p>
<hr data-start="2116" data-end="2119">
<h2 data-section-id="bvnf40" data-start="2121" data-end="2143">📊 Output Artifacts</h2>
<p data-start="2145" data-end="2161">After execution:</p>
<ul data-start="2163" data-end="2254">
<li data-section-id="1x5c7c2" data-start="2163" data-end="2205">
📄 Terminal Report (real-time results)
</li>
<li data-section-id="1gqy79d" data-start="2206" data-end="2254">
📁 JSON Report (for automation and auditing)
</li>
</ul>
<hr data-start="2256" data-end="2259">
<h3 data-section-id="77qgsp" data-start="2261" data-end="2292">📁 Example Report Structure</h3>
<pre class="overflow-visible! px-0!" data-start="2294" data-end="2341"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>reports/</span><br><span>└── gatekeeper_report.json</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="2343" data-end="2346">
<h2 data-section-id="1ft51hc" data-start="2348" data-end="2371">🔄 CI/CD Integration</h2>
<p data-start="2373" data-end="2473">GateKeeper can be integrated into CI/CD pipelines to enforce <strong data-start="2434" data-end="2472">pre-deployment security validation</strong>.</p>
<hr data-start="2475" data-end="2478">
<h3 data-section-id="1hmdww" data-start="2480" data-end="2509">⚙️ GitHub Actions Example</h3>
<pre class="overflow-visible! px-0!" data-start="2511" data-end="3003"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>name: GateKeeper Scan</span><br><br><span>on: [push]</span><br><br><span>jobs:</span><br><span>  security-test:</span><br><span>    runs-on: ubuntu-latest</span><br><br><span>    steps:</span><br><span>      - name: Checkout Repository</span><br><span>        uses: actions/checkout@v3</span><br><br><span>      - name: Set Up Python</span><br><span>        uses: actions/setup-python@v4</span><br><span>        with:</span><br><span>          python-version: </span><span class="ͼk">'3.11'</span><br><br><span>      - name: Install Dependencies</span><br><span>        run: pip install -r requirements.txt</span><br><br><span>      - name: Run GateKeeper Tests</span><br><span>        env:</span><br><span>          BASE_URL: https://dummyjson.com</span><br><span>        run: pytest tests/ -v</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="3005" data-end="3008">
<h2 data-section-id="1b5tdv" data-start="3010" data-end="3054">🚦 Deployment Gate (Security Enforcement)</h2>
<p data-start="3056" data-end="3143">GateKeeper can be configured to <strong data-start="3088" data-end="3109">block deployments</strong> when critical risks are detected.</p>
<hr data-start="3145" data-end="3148">
<h3 data-section-id="1p9w0z1" data-start="3150" data-end="3170">🔐 Example Logic</h3>
<pre class="overflow-visible! px-0!" data-start="3172" data-end="3276"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼg">if</span><span> </span><span class="ͼm">risk_score</span><span> </span><span class="ͼg">&gt;=</span><span> </span><span class="ͼj">75</span><span>:</span><br><span>    </span><span class="ͼm">print</span><span>(</span><span class="ͼk">"CRITICAL RISK DETECTED - BLOCKING DEPLOYMENT"</span><span>)</span><br><span>    </span><span class="ͼm">exit</span><span>(</span><span class="ͼj">1</span><span>)</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="3278" data-end="3281">
<h2 data-section-id="cwj7at" data-start="3283" data-end="3304">📊 Risk Thresholds</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Score Range | Risk Level | Action
-- | -- | --
0–25 | LOW | Allow
26–50 | MEDIUM | Review
51–75 | HIGH | Warning
76+ | CRITICAL | Block Deployment

</div></div>
<hr data-start="3585" data-end="3588">
<h2 data-section-id="1rpztg3" data-start="3590" data-end="3612">🧠 Why This Matters</h2>
<ul data-start="3614" data-end="3805">
<li data-section-id="d48sza" data-start="3614" data-end="3654">
🔐 Detects API security issues early
</li>
<li data-section-id="18s74ez" data-start="3655" data-end="3705">
⚡ Integrates directly into developer workflows
</li>
<li data-section-id="1147hvz" data-start="3706" data-end="3754">
🚀 Enables <strong data-start="3719" data-end="3752">shift-left security practices</strong>
</li>
<li data-section-id="dmrt9l" data-start="3755" data-end="3805">
🧪 Bridges QA testing with security validation</li></ul><!--EndFragment-->
</body>
</html>