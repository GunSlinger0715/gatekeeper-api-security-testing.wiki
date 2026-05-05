<html>
<body>
<!--StartFragment--><h2 data-section-id="19eivy3" data-start="282" data-end="304">🚀 Deployment Guide</h2>
<hr data-start="306" data-end="309">
<h2 data-section-id="1602haj" data-start="311" data-end="325">🔐 Overview</h2>
<p data-start="327" data-end="450">Project GateKeeper is designed to be lightweight and easy to deploy in both <strong data-start="403" data-end="425">local environments</strong> and <strong data-start="430" data-end="449">CI/CD pipelines</strong>.</p>
<p data-start="452" data-end="472">It enables teams to:</p>
<ul data-start="473" data-end="596">
<li data-section-id="gpbsqg" data-start="473" data-end="509">
Test APIs against real endpoints
</li>
<li data-section-id="o9jz0q" data-start="510" data-end="541">
Detect security risks early
</li>
<li data-section-id="1q5w34i" data-start="542" data-end="596">
Integrate security checks into automated workflows
</li>
</ul>
<hr data-start="598" data-end="601">
<h2 data-section-id="16qpaeu" data-start="603" data-end="622">⚙️ Prerequisites</h2>
<p data-start="624" data-end="660">Before deploying GateKeeper, ensure:</p>
<ul data-start="662" data-end="737">
<li data-section-id="lxxodn" data-start="662" data-end="676">
Python 3.10+
</li>
<li data-section-id="ipzmrl" data-start="677" data-end="692">
pip installed
</li>
<li data-section-id="sgeata" data-start="693" data-end="737">
Internet access (for external API testing)
</li>
</ul>
<hr data-start="739" data-end="742">
<h2 data-section-id="hwjzgi" data-start="744" data-end="762">📦 Installation</h2>
<h3 data-section-id="1g9upm6" data-start="764" data-end="791">📥 Clone the Repository</h3>
<pre class="overflow-visible! px-0!" data-start="793" data-end="888"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼl">git</span><span> clone https://github.com/your-repo/project-gatekeeper.git</span><br><span class="ͼl">cd</span><span> project-gatekeeper</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="890" data-end="893">
<h3 data-section-id="1t6q7hx" data-start="895" data-end="922">📦 Install Dependencies</h3>
<pre class="overflow-visible! px-0!" data-start="924" data-end="967"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>pip install </span><span class="ͼn">-r</span><span> requirements.txt</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="969" data-end="972">
<h2 data-section-id="1crgzkc" data-start="974" data-end="1005">🌐 Environment Configuration</h2>
<h3 data-section-id="lorrv" data-start="1007" data-end="1036">🔹 Required Configuration</h3>
<p data-start="1038" data-end="1057">Set the target API:</p>
<pre class="overflow-visible! px-0!" data-start="1059" data-end="1108"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼg">export</span><span> </span><span class="ͼm">BASE_URL</span><span class="ͼg">=</span><span>https://dummyjson.com</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="1110" data-end="1113">
<h3 data-section-id="1bdfiwz" data-start="1115" data-end="1155">🔹 Optional Configuration (Advanced)</h3>
<pre class="overflow-visible! px-0!" data-start="1157" data-end="1279"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼg">export</span><span> </span><span class="ͼm">TIMEOUT</span><span class="ͼg">=</span><span class="ͼj">10</span><br><span class="ͼg">export</span><span> </span><span class="ͼm">ENABLE_HEADER_CHECKS</span><span class="ͼg">=</span><span class="ͼj">true</span><br><span class="ͼg">export</span><span> </span><span class="ͼm">ENABLE_TOKEN_ANALYSIS</span><span class="ͼg">=</span><span class="ͼj">true</span><br><span class="ͼg">export</span><span> </span><span class="ͼm">OUTPUT_FORMAT</span><span class="ͼg">=</span><span>json</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="1281" data-end="1350">💡 These options allow customization of analysis behavior and output.</p>
<hr data-start="1352" data-end="1355">
<h2 data-section-id="vtn2et" data-start="1357" data-end="1389">🧪 Running GateKeeper Locally</h2>
<pre class="overflow-visible! px-0!" data-start="1391" data-end="1419"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>pytest tests/ </span><span class="ͼn">-v</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="1421" data-end="1424">
<h2 data-section-id="1qvjqwv" data-start="1426" data-end="1461">🔍 What Happens During Execution</h2>
<p data-start="1463" data-end="1479">GateKeeper will:</p>
<ul data-start="1481" data-end="1748">
<li data-section-id="1c1aae8" data-start="1481" data-end="1520">
Send requests to the configured API
</li>
<li data-section-id="1540734" data-start="1521" data-end="1646">
Analyze responses for:
<ul data-start="1548" data-end="1646">
<li data-section-id="1pt255z" data-start="1548" data-end="1575">
Sensitive data exposure
</li>
<li data-section-id="lvjhws" data-start="1578" data-end="1597">
Token anomalies
</li>
<li data-section-id="ef612q" data-start="1600" data-end="1620">
Security headers
</li>
<li data-section-id="7rti5g" data-start="1623" data-end="1646">
Information leakage
</li>
</ul>
</li>
<li data-section-id="2e59mv" data-start="1647" data-end="1748">
Generate:
<ul data-start="1661" data-end="1748">
<li data-section-id="1g4wpmy" data-start="1661" data-end="1692">
Color-coded terminal output
</li>
<li data-section-id="1hl7gay" data-start="1695" data-end="1719">
Risk scoring summary
</li>
<li data-section-id="yy7g8h" data-start="1722" data-end="1748">
JSON report (optional)
</li>
</ul>
</li>
</ul>
<hr data-start="1750" data-end="1753">
<h2 data-section-id="pdf0hv" data-start="1755" data-end="1777">📌 Example Test Run</h2>
<pre class="overflow-visible! px-0!" data-start="1779" data-end="1862"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼg">export</span><span> </span><span class="ͼm">BASE_URL</span><span class="ͼg">=</span><span>https://dummyjson.com</span><br><span>pytest tests/test_api_security.py</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="1864" data-end="1867">
<h3 data-section-id="afxxla" data-start="1869" data-end="1891">📡 Endpoint Tested</h3>
<pre class="overflow-visible! px-0!" data-start="1893" data-end="1917"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>GET /users/1</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="1919" data-end="1922">
<h2 data-section-id="bvnf40" data-start="1924" data-end="1946">📊 Output Artifacts</h2>
<p data-start="1948" data-end="1964">After execution:</p>
<ul data-start="1966" data-end="2057">
<li data-section-id="1x5c7c2" data-start="1966" data-end="2008">
📄 Terminal Report (real-time results)
</li>
<li data-section-id="1gqy79d" data-start="2009" data-end="2057">
📁 JSON Report (for automation and auditing)
</li>
</ul>
<hr data-start="2059" data-end="2062">
<h3 data-section-id="77qgsp" data-start="2064" data-end="2095">📁 Example Report Structure</h3>
<pre class="overflow-visible! px-0!" data-start="2097" data-end="2144"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>reports/</span><br><span>└── gatekeeper_report.json</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="2146" data-end="2149">
<h2 data-section-id="1ft51hc" data-start="2151" data-end="2174">🔄 CI/CD Integration</h2>
<p data-start="2176" data-end="2276">GateKeeper can be integrated into CI/CD pipelines to enforce <strong data-start="2237" data-end="2275">pre-deployment security validation</strong>.</p>
<hr data-start="2278" data-end="2281">
<h3 data-section-id="1hmdww" data-start="2283" data-end="2312">⚙️ GitHub Actions Example</h3>
<pre class="overflow-visible! px-0!" data-start="2314" data-end="2806"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>name: GateKeeper Scan</span><br><br><span>on: [push]</span><br><br><span>jobs:</span><br><span>  security-test:</span><br><span>    runs-on: ubuntu-latest</span><br><br><span>    steps:</span><br><span>      - name: Checkout Repository</span><br><span>        uses: actions/checkout@v3</span><br><br><span>      - name: Set Up Python</span><br><span>        uses: actions/setup-python@v4</span><br><span>        with:</span><br><span>          python-version: </span><span class="ͼk">'3.11'</span><br><br><span>      - name: Install Dependencies</span><br><span>        run: pip install -r requirements.txt</span><br><br><span>      - name: Run GateKeeper Tests</span><br><span>        env:</span><br><span>          BASE_URL: https://dummyjson.com</span><br><span>        run: pytest tests/ -v</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="2808" data-end="2811">
<h2 data-section-id="1b5tdv" data-start="2813" data-end="2857">🚦 Deployment Gate (Security Enforcement)</h2>
<p data-start="2859" data-end="2946">GateKeeper can be configured to <strong data-start="2891" data-end="2912">block deployments</strong> when critical risks are detected.</p>
<hr data-start="2948" data-end="2951">
<h3 data-section-id="1p9w0z1" data-start="2953" data-end="2973">🔐 Example Logic</h3>
<pre class="overflow-visible! px-0!" data-start="2975" data-end="3079"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼg">if</span><span> </span><span class="ͼm">risk_score</span><span> </span><span class="ͼg">&gt;=</span><span> </span><span class="ͼj">75</span><span>:</span><br><span>    </span><span class="ͼm">print</span><span>(</span><span class="ͼk">"CRITICAL RISK DETECTED - BLOCKING DEPLOYMENT"</span><span>)</span><br><span>    </span><span class="ͼm">exit</span><span>(</span><span class="ͼj">1</span><span>)</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="3081" data-end="3084">
<h2 data-section-id="cwj7at" data-start="3086" data-end="3107">📊 Risk Thresholds</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Score Range | Risk Level | Action
-- | -- | --
0–25 | LOW | Allow
26–50 | MEDIUM | Review
51–75 | HIGH | Warning
76+ | CRITICAL | Block Deployment

</div></div>
<hr data-start="3388" data-end="3391">
<h2 data-section-id="1rpztg3" data-start="3393" data-end="3415">🧠 Why This Matters</h2>
<ul data-start="3417" data-end="3608">
<li data-section-id="d48sza" data-start="3417" data-end="3457">
🔐 Detects API security issues early
</li>
<li data-section-id="18s74ez" data-start="3458" data-end="3508">
⚡ Integrates directly into developer workflows
</li>
<li data-section-id="1147hvz" data-start="3509" data-end="3557">
🚀 Enables <strong data-start="3522" data-end="3555">shift-left security practices</strong>
</li>
<li data-section-id="dmrt9l" data-start="3558" data-end="3608">
🧪 Bridges QA testing with security validation
</li>
</ul>
<!--EndFragment-->
</body>
</html>