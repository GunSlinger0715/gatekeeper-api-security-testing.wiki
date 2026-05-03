<html>
<body>
<!--StartFragment--><h2 data-section-id="asq6ig" data-start="401" data-end="426">🛡️ Project GateKeeper</h2>
<h3 data-section-id="cibsat" data-start="428" data-end="440">Overview</h3>
<p data-start="442" data-end="668">GateKeeper is an API security testing framework designed to evaluate REST endpoints for common security weaknesses. It combines functional validation with security analysis to provide actionable insights into API risk posture.</p>
<p data-start="670" data-end="714">The framework performs automated checks for:</p>
<ul data-start="715" data-end="815">
<li data-section-id="1oizt2j" data-start="715" data-end="730">
Data exposure
</li>
<li data-section-id="su4ois" data-start="731" data-end="752">
Information leakage
</li>
<li data-section-id="17npypy" data-start="753" data-end="780">
Security header integrity
</li>
<li data-section-id="vl9iin" data-start="781" data-end="815">
Risk-based scoring and reporting
</li>
</ul>
<p data-start="817" data-end="921">GateKeeper produces both human-readable console output and structured JSON results for further analysis.</p>
<hr data-start="923" data-end="926">
<h2 data-section-id="1ez9ai2" data-start="928" data-end="944">🎯 Objectives</h2>
<p data-start="946" data-end="982">The primary goals of GateKeeper are:</p>
<ul data-start="984" data-end="1245">
<li data-section-id="l4arpd" data-start="984" data-end="1038">
Identify security misconfigurations in API responses
</li>
<li data-section-id="1rbwuuf" data-start="1039" data-end="1089">
Detect potential data exposure and leakage risks
</li>
<li data-section-id="1bwsgwf" data-start="1090" data-end="1140">
Enforce best practices for HTTP security headers
</li>
<li data-section-id="mk1x8y" data-start="1141" data-end="1184">
Provide a standardized risk scoring model
</li>
<li data-section-id="v0lnjj" data-start="1185" data-end="1245">
Enable extensible security testing for future enhancements
</li>
</ul>
<hr data-start="1247" data-end="1250">
<h2 data-section-id="q700hr" data-start="1252" data-end="1270">🧱 Architecture</h2>
<p data-start="1272" data-end="1308">GateKeeper follows a modular design:</p>
<pre class="overflow-visible! px-0!" data-start="1310" data-end="1602"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>tests/</span><br><span>  └── test_endpoints.py       # API test cases</span><br><br><span>utils/</span><br><span>  ├── security.py             # Detection logic</span><br><span>  ├── output.py               # Reporting, scoring, export</span><br><span>  └── api_client.py           # Request handling</span><br><br><span>config/</span><br><span>  └── config.py               # Environment configuration</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h3 data-section-id="1k7339f" data-start="1604" data-end="1634">Component Responsibilities</h3>
<ul data-start="1636" data-end="1945">
<li data-section-id="ikb9e6" data-start="1636" data-end="1700">
<strong data-start="1638" data-end="1648">tests/</strong><br data-start="1648" data-end="1651">
Executes API calls and triggers security checks
</li>
<li data-section-id="kzow53" data-start="1702" data-end="1827">
<strong data-start="1704" data-end="1719">security.py</strong><br data-start="1719" data-end="1722">
Contains detection logic:
<ul data-start="1752" data-end="1827">
<li data-section-id="1hpxtum" data-start="1752" data-end="1774">
Data exposure checks
</li>
<li data-section-id="1ui8tkh" data-start="1777" data-end="1805">
Information leakage checks
</li>
<li data-section-id="1y7h8qk" data-start="1808" data-end="1827">
Header validation
</li>
</ul>
</li>
<li data-section-id="zzidax" data-start="1829" data-end="1945">
<strong data-start="1831" data-end="1844">output.py</strong><br data-start="1844" data-end="1847">
Handles:
<ul data-start="1860" data-end="1945">
<li data-section-id="t6yvlk" data-start="1860" data-end="1890">
Console output (color-coded)
</li>
<li data-section-id="32m0w6" data-start="1893" data-end="1907">
Risk scoring
</li>
<li data-section-id="el5tpm" data-start="1910" data-end="1929">
Summary reporting
</li>
<li data-section-id="1yod66s" data-start="1932" data-end="1945">
JSON export
</li>
</ul>
</li>
</ul>
<hr data-start="1947" data-end="1950">
<h2 data-section-id="4ulpzf" data-start="1952" data-end="1973">🔐 Security Checks</h2>
<h3 data-section-id="1w9ebjp" data-start="1975" data-end="2005">1. Data Exposure Detection</h3>
<p data-start="2006" data-end="2070">Identifies potentially sensitive data returned in API responses.</p>
<hr data-start="2072" data-end="2075">
<h3 data-section-id="c4vzh5" data-start="2077" data-end="2113">2. Information Leakage Detection</h3>
<p data-start="2114" data-end="2178">Detects exposure of internal system details via headers such as:</p>
<ul data-start="2179" data-end="2206">
<li data-section-id="w5tqr1" data-start="2179" data-end="2189">
<code data-start="2181" data-end="2189">Server</code>
</li>
<li data-section-id="63vhed" data-start="2190" data-end="2206">
<code data-start="2192" data-end="2206">X-Powered-By</code>
</li>
</ul>
<hr data-start="2208" data-end="2211">
<h3 data-section-id="1ohxlit" data-start="2213" data-end="2245">3. Security Header Integrity</h3>
<p data-start="2247" data-end="2299">Validates presence and configuration of key headers:</p>
<ul data-start="2301" data-end="2436">
<li data-section-id="17xpsxi" data-start="2301" data-end="2328">
Strict-Transport-Security
</li>
<li data-section-id="2qnx8d" data-start="2329" data-end="2346">
X-Frame-Options
</li>
<li data-section-id="1eykl1z" data-start="2347" data-end="2372">
Content-Security-Policy
</li>
<li data-section-id="flwyhy" data-start="2373" data-end="2390">
Referrer-Policy
</li>
<li data-section-id="1piden1" data-start="2391" data-end="2411">
Permissions-Policy
</li>
<li data-section-id="kb5xj0" data-start="2412" data-end="2436">
X-Content-Type-Options
</li>
</ul>
<hr data-start="2438" data-end="2441">
<h2 data-section-id="i9mqd6" data-start="2443" data-end="2463">📊 Scoring System</h2>
<p data-start="2465" data-end="2525">Each endpoint is evaluated using a risk-based scoring model.</p>
<h3 data-section-id="26lcg5" data-start="2527" data-end="2544">Scoring Logic</h3>
<ul data-start="2546" data-end="2677">
<li data-section-id="apyap7" data-start="2546" data-end="2571">
Starting Score: <strong data-start="2564" data-end="2571">100</strong>
</li>
<li data-section-id="1jb1c1c" data-start="2572" data-end="2677">
Deductions applied for:
<ul data-start="2600" data-end="2677">
<li data-section-id="l0z75i" data-start="2600" data-end="2626">
Missing security headers
</li>
<li data-section-id="su4ois" data-start="2629" data-end="2650">
Information leakage
</li>
<li data-section-id="lu8urh" data-start="2653" data-end="2677">
Data exposure findings
</li>
</ul>
</li>
</ul>
<h3 data-section-id="8isom8" data-start="2679" data-end="2694">Risk Levels</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Score Range | Risk Level
-- | --
80–100 | LOW RISK
60–79 | MEDIUM RISK
0–59 | HIGH RISK

</div></div>
<hr data-start="2836" data-end="2839">
<h2 data-section-id="1brp7et" data-start="2841" data-end="2866">🖥️ Output &amp; Reporting</h2>
<h3 data-section-id="1upiv8u" data-start="2868" data-end="2886">Console Output</h3>
<ul data-start="2887" data-end="2972">
<li data-section-id="1p3fuvp" data-start="2887" data-end="2972">
Color-coded results:
<ul data-start="2912" data-end="2972">
<li data-section-id="12lowol" data-start="2912" data-end="2928">
✅ Green → Pass
</li>
<li data-section-id="1ocoycb" data-start="2931" data-end="2952">
⚠️ Yellow → Warning
</li>
<li data-section-id="ez1zb9" data-start="2955" data-end="2972">
❌ Red → Failure
</li>
</ul>
</li>
</ul>
<hr data-start="2974" data-end="2977">
<h3 data-section-id="19iej16" data-start="2979" data-end="2994">JSON Export</h3>
<p data-start="2996" data-end="3026">GateKeeper exports results to:</p>
<pre class="overflow-visible! px-0!" data-start="3028" data-end="3059"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>gatekeeper_results.json</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="3061" data-end="3069">Example:</p>
<pre class="overflow-visible! px-0!" data-start="3071" data-end="3183"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>[</span><br><span>  {</span><br><span>    "method": </span><span class="ͼk">"GET"</span><span>,</span><br><span>    "endpoint": </span><span class="ͼk">"/post/1"</span><span>,</span><br><span>    "score": </span><span class="ͼj">55</span><span>,</span><br><span>    "risk": </span><span class="ͼk">"HIGH RISK"</span><br><span>  }</span><br><span>]</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="3185" data-end="3188">
<h2 data-section-id="nfsavu" data-start="3190" data-end="3216">🗺️ Development Roadmap</h2>
<p data-start="3218" data-end="3258">GateKeeper is being developed in phases:</p>
<hr data-start="3260" data-end="3263">
<h3 data-section-id="xv55tw" data-start="3265" data-end="3293">Phase 1 — Core Testing ✅</h3>
<ul data-start="3294" data-end="3341">
<li data-section-id="1db06e8" data-start="3294" data-end="3315">
Endpoint validation
</li>
<li data-section-id="1lajv7i" data-start="3316" data-end="3341">
Basic response handling
</li>
</ul>
<hr data-start="3343" data-end="3346">
<h3 data-section-id="tg32b2" data-start="3348" data-end="3381">Phase 2 — Security Analysis ✅</h3>
<ul data-start="3382" data-end="3495">
<li data-section-id="rm5j1h" data-start="3382" data-end="3407">
Header integrity checks
</li>
<li data-section-id="1q7lnrf" data-start="3408" data-end="3439">
Information leakage detection
</li>
<li data-section-id="1io6wcj" data-start="3440" data-end="3461">
Risk scoring system
</li>
<li data-section-id="11beq41" data-start="3462" data-end="3481">
Console reporting
</li>
<li data-section-id="1yod66s" data-start="3482" data-end="3495">
JSON export
</li>
</ul>
<hr data-start="3497" data-end="3500">
<h3 data-section-id="e7gc02" data-start="3502" data-end="3544">Phase 3 — Advanced Detection (Planned)</h3>
<h4 data-start="3546" data-end="3584">Sensitive Field Pattern Detection</h4>
<p data-start="3585" data-end="3641">Detect sensitive data in API response bodies, including:</p>
<ul data-start="3643" data-end="3735">
<li data-section-id="wk4l9g" data-start="3643" data-end="3660">
Email addresses
</li>
<li data-section-id="1b45azq" data-start="3661" data-end="3678">
Password fields
</li>
<li data-section-id="v2jtog" data-start="3679" data-end="3702">
Authentication tokens
</li>
<li data-section-id="an8g89" data-start="3703" data-end="3735">
Social Security Numbers (SSNs)
</li>
</ul>
<p data-start="3737" data-end="3807"><strong data-start="3737" data-end="3750">Priority:</strong> High<br data-start="3755" data-end="3758">
<strong data-start="3758" data-end="3773">Dependency:</strong> Builds on Phase 2 detection logic</p>
<hr data-start="3809" data-end="3812">
<h2 data-section-id="8yvppy" data-start="3814" data-end="3839">🚀 Future Enhancements</h2>
<ul data-start="3841" data-end="4014">
<li data-section-id="17px83w" data-start="3841" data-end="3884">
HTML report generation (visual dashboard)
</li>
<li data-section-id="zm6m59" data-start="3885" data-end="3921">
CI/CD integration (GitHub Actions)
</li>
<li data-section-id="18hstke" data-start="3922" data-end="3964">
Authentication and authorization testing
</li>
<li data-section-id="1wx1aaa" data-start="3965" data-end="3993">
Historical result tracking
</li>
<li data-section-id="1lc9yd7" data-start="3994" data-end="4014">
Custom rule engine</li></ul><!--EndFragment-->
</body>
</html>
