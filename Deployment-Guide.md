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
<h2 data-section-id="hwjzgi" data-start="642" data-end="660">📦 Installation</h2>
<h3 data-section-id="6psk1i" data-start="662" data-end="686">Clone the Repository</h3>
<pre class="overflow-visible! px-0!" data-start="688" data-end="783"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼl">git</span><span> clone https://github.com/your-repo/project-gatekeeper.git</span><br><span class="ͼl">cd</span><span> project-gatekeeper</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="785" data-end="788">
<h3 data-section-id="s8fvym" data-start="790" data-end="814">Install Dependencies</h3>
<pre class="overflow-visible! px-0!" data-start="816" data-end="859"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>pip install </span><span class="ͼn">-r</span><span> requirements.txt</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="861" data-end="864">
<h2 data-section-id="1crgzkc" data-start="866" data-end="897">🌐 Environment Configuration</h2>
<h3 data-section-id="lorrv" data-start="899" data-end="928">🔹 Required Configuration</h3>
<p data-start="930" data-end="949">Set the target API:</p>
<pre class="overflow-visible! px-0!" data-start="951" data-end="1000"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼg">export</span><span> </span><span class="ͼm">BASE_URL</span><span class="ͼg">=</span><span>https://dummyjson.com</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="1002" data-end="1005">
<h3 data-section-id="1bdfiwz" data-start="1007" data-end="1047">🔹 Optional Configuration (Advanced)</h3>
<pre class="overflow-visible! px-0!" data-start="1049" data-end="1171"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼg">export</span><span> </span><span class="ͼm">TIMEOUT</span><span class="ͼg">=</span><span class="ͼj">10</span><br><span class="ͼg">export</span><span> </span><span class="ͼm">ENABLE_HEADER_CHECKS</span><span class="ͼg">=</span><span class="ͼj">true</span><br><span class="ͼg">export</span><span> </span><span class="ͼm">ENABLE_TOKEN_ANALYSIS</span><span class="ͼg">=</span><span class="ͼj">true</span><br><span class="ͼg">export</span><span> </span><span class="ͼm">OUTPUT_FORMAT</span><span class="ͼg">=</span><span>json</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="1173" data-end="1242">💡 These options allow customization of analysis behavior and output.</p>
<hr data-start="1244" data-end="1247">
<h2 data-section-id="vtn2et" data-start="1249" data-end="1281">🧪 Running GateKeeper Locally</h2>
<pre class="overflow-visible! px-0!" data-start="1283" data-end="1311"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>pytest tests/ </span><span class="ͼn">-v</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="1313" data-end="1316">
<h3 data-section-id="1au6c9o" data-start="1318" data-end="1354">🔍 What Happens During Execution</h3>
<p data-start="1356" data-end="1372">GateKeeper will:</p>
<ul data-start="1374" data-end="1641">
<li data-section-id="1c1aae8" data-start="1374" data-end="1413">
Send requests to the configured API
</li>
<li data-section-id="1540734" data-start="1414" data-end="1539">
Analyze responses for:
<ul data-start="1441" data-end="1539">
<li data-section-id="1pt255z" data-start="1441" data-end="1468">
Sensitive data exposure
</li>
<li data-section-id="lvjhws" data-start="1471" data-end="1490">
Token anomalies
</li>
<li data-section-id="ef612q" data-start="1493" data-end="1513">
Security headers
</li>
<li data-section-id="7rti5g" data-start="1516" data-end="1539">
Information leakage
</li>
</ul>
</li>
<li data-section-id="2e59mv" data-start="1540" data-end="1641">
Generate:
<ul data-start="1554" data-end="1641">
<li data-section-id="1g4wpmy" data-start="1554" data-end="1585">
Color-coded terminal output
</li>
<li data-section-id="1hl7gay" data-start="1588" data-end="1612">
Risk scoring summary
</li>
<li data-section-id="yy7g8h" data-start="1615" data-end="1641">
JSON report (optional)
</li>
</ul>
</li>
</ul>
<hr data-start="1643" data-end="1646">
<h2 data-section-id="pdf0hv" data-start="1648" data-end="1670">📌 Example Test Run</h2>
<pre class="overflow-visible! px-0!" data-start="1672" data-end="1748"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼm">BASE_URL</span><span class="ͼg">=</span><span>https://dummyjson.com pytest tests/test_api_security.py</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h3 data-section-id="1q8u0sy" data-start="1750" data-end="1769">Endpoint Tested</h3>
<pre class="overflow-visible! px-0!" data-start="1771" data-end="1791"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>GET /users/1</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="1793" data-end="1796">
<h2 data-section-id="bvnf40" data-start="1798" data-end="1820">📊 Output Artifacts</h2>
<p data-start="1822" data-end="1838">After execution:</p>
<ul data-start="1840" data-end="1931">
<li data-section-id="1x5c7c2" data-start="1840" data-end="1882">
📄 Terminal Report (real-time results)
</li>
<li data-section-id="1gqy79d" data-start="1883" data-end="1931">
📁 JSON Report (for automation and auditing)
</li>
</ul>
<hr data-start="1933" data-end="1936">
<h3 data-section-id="77qgsp" data-start="1938" data-end="1969">📁 Example Report Structure</h3>
<pre class="overflow-visible! px-0!" data-start="1971" data-end="2018"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>reports/</span><br><span>└── gatekeeper_report.json</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="2020" data-end="2023">
<h2 data-section-id="1ft51hc" data-start="2025" data-end="2048">🔄 CI/CD Integration</h2>
<p data-start="2050" data-end="2150">GateKeeper can be integrated into CI/CD pipelines to enforce <strong data-start="2111" data-end="2149">pre-deployment security validation</strong>.</p>
<hr data-start="2152" data-end="2155">
<h3 data-section-id="1hmdww" data-start="2157" data-end="2186">⚙️ GitHub Actions Example</h3>
<pre class="overflow-visible! px-0!" data-start="2188" data-end="2704"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>name: GateKeeper Scan</span><br><br><span>on: [push]</span><br><br><span>jobs:</span><br><span>  security-test:</span><br><span>    runs-on: ubuntu-latest</span><br><br><span>    steps:</span><br><span>      - name: Checkout Repository</span><br><span>        uses: actions/checkout@v3</span><br><br><span>      - name: Set Up Python</span><br><span>        uses: actions/setup-python@v4</span><br><span>        with:</span><br><span>          python-version: </span><span class="ͼk">'3.11'</span><br><br><span>      - name: Install Dependencies</span><br><span>        run: </span><span class="ͼk">|</span><br><span>          pip install -r requirements.txt</span><br><br><span>      - name: Run GateKeeper Tests</span><br><span>        env:</span><br><span>          BASE_URL: https://dummyjson.com</span><br><span>        run: </span><span class="ͼk">|</span><br><span>          pytest tests/ -v</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="2706" data-end="2709">
<h2 data-section-id="1b5tdv" data-start="2711" data-end="2755">🚦 Deployment Gate (Security Enforcement)</h2>
<p data-start="2757" data-end="2844">GateKeeper can be configured to <strong data-start="2789" data-end="2810">block deployments</strong> when critical risks are detected.</p>
<hr data-start="2846" data-end="2849">
<h3 data-section-id="1p9w0z1" data-start="2851" data-end="2871">🔐 Example Logic</h3>
<pre class="overflow-visible! px-0!" data-start="2873" data-end="2979"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼg">if</span><span> </span><span class="ͼm">risk_score</span><span> </span><span class="ͼg">&gt;=</span><span> </span><span class="ͼj">75</span><span>:</span><br><span>    </span><span class="ͼm">print</span><span>(</span><span class="ͼk">"❌ CRITICAL RISK DETECTED - BLOCKING DEPLOYMENT"</span><span>)</span><br><span>    </span><span class="ͼm">exit</span><span>(</span><span class="ͼj">1</span><span>)</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="2981" data-end="2984">
<h3 data-section-id="jrqnbq" data-start="2986" data-end="3008">📊 Risk Thresholds</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Score Range | Risk Level | Action
-- | -- | --
0–25 | LOW | Allow
26–50 | MEDIUM | Review
51–75 | HIGH | Warning
76+ | CRITICAL | Block Deployment

</div></div>
<hr data-start="3307" data-end="3310">
<h2 data-section-id="1rpztg3" data-start="3312" data-end="3334">🧠 Why This Matters</h2>
<ul data-start="3336" data-end="3527">
<li data-section-id="d48sza" data-start="3336" data-end="3376">
🔐 Detects API security issues early
</li>
<li data-section-id="18s74ez" data-start="3377" data-end="3427">
⚡ Integrates directly into developer workflows
</li>
<li data-section-id="1147hvz" data-start="3428" data-end="3476">
🚀 Enables <strong data-start="3441" data-end="3474">shift-left security practices</strong>
</li>
<li data-section-id="dmrt9l" data-start="3477" data-end="3527">
🧪 Bridges QA testing with security validation</li></ul><!--EndFragment-->
</body>
</html>