<h2>🛡️ Project GateKeeper</h2>

<hr>

<h2>🔐 Overview</h2>

<p>
GateKeeper is an API security testing framework designed to evaluate REST endpoints for common security weaknesses.
It combines <strong>functional validation</strong> with <strong>security analysis</strong> to provide actionable insights into API risk posture.
</p>

<p>The framework performs automated checks for:</p>

<ul>
  <li>Data exposure</li>
  <li>Information leakage</li>
  <li>Security header integrity</li>
  <li>Risk-based scoring and reporting</li>
</ul>

<p>
GateKeeper produces both <strong>human-readable console output</strong> and <strong>structured JSON results</strong> for further analysis.
</p>

<hr>

<h2>🎯 Objectives</h2>

<ul>
  <li>Identify security misconfigurations in API responses</li>
  <li>Detect potential data exposure and leakage risks</li>
  <li>Enforce best practices for HTTP security headers</li>
  <li>Provide a standardized risk scoring model</li>
  <li>Enable extensible security testing for future enhancements</li>
</ul>

<hr>

<h2>🧱 Architecture</h2>

<p>GateKeeper follows a modular design:</p>

<img src="https://github.com/user-attachments/assets/7eac559a-0da8-4bc9-acc1-73ee4ee6e9c2" alt="GateKeeper Architecture" width="800">

<hr>

<h3>🧩 Component Responsibilities</h3>

<ul>
  <li>
    <strong>tests/</strong><br>
    Executes API calls and triggers security checks
  </li>

  <li>
    <strong>security.py</strong><br>
    Contains detection logic:
    <ul>
      <li>Data exposure checks</li>
      <li>Information leakage checks</li>
      <li>Header validation</li>
    </ul>
  </li>

  <li>
    <strong>output.py</strong><br>
    Handles:
    <ul>
      <li>Console output (color-coded)</li>
      <li>Risk scoring</li>
      <li>Summary reporting</li>
      <li>JSON export</li>
    </ul>
  </li>
</ul>

<hr>

<h2>🔐 Security Checks</h2>

<h3>1. Data Exposure Detection</h3>
<p>Identifies potentially sensitive data returned in API responses.</p>

<hr>

<h3>2. Information Leakage Detection</h3>
<p>Detects exposure of internal system details via headers such as:</p>

<ul>
  <li><code>Server</code></li>
  <li><code>X-Powered-By</code></li>
</ul>

<hr>

<h3>3. Security Header Integrity</h3>
<p>Validates presence and configuration of key headers:</p>

<ul>
  <li>Strict-Transport-Security</li>
  <li>X-Frame-Options</li>
  <li>Content-Security-Policy</li>
  <li>Referrer-Policy</li>
  <li>Permissions-Policy</li>
  <li>X-Content-Type-Options</li>
</ul>

<hr>

<h2>📊 Scoring System</h2>

<p>Each endpoint is evaluated using a risk-based scoring model.</p>

<h3>Scoring Logic</h3>

<ul>
  <li>Starting Score: <strong>100</strong></li>
  <li>
    Deductions applied for:
    <ul>
      <li>Missing security headers</li>
      <li>Information leakage</li>
      <li>Data exposure findings</li>
    </ul>
  </li>
</ul>

<h3>Risk Levels</h3>

<table>
  <tr>
    <th>Score Range</th>
    <th>Risk Level</th>
  </tr>
  <tr>
    <td>80–100</td>
    <td>LOW RISK</td>
  </tr>
  <tr>
    <td>60–79</td>
    <td>MEDIUM RISK</td>
  </tr>
  <tr>
    <td>0–59</td>
    <td>HIGH RISK</td>
  </tr>
</table>

<hr>

<h2>🖥️ Output & Reporting</h2>

<h3>Console Output</h3>

<ul>
  <li>
    Color-coded results:
    <ul>
      <li>✅ Green → Pass</li>
      <li>⚠️ Yellow → Warning</li>
      <li>❌ Red → Failure</li>
    </ul>
  </li>
</ul>

<hr>

<h3>JSON Export</h3>

<p>GateKeeper exports structured results for automation and auditing:</p>

<img src="https://github.com/user-attachments/assets/b902d1c5-ae1f-4000-9762-174595204d24" width="400">

<p><strong>Example:</strong></p>

<img src="https://github.com/user-attachments/assets/9c120bb9-a9a8-4a5d-9068-f3e998db353b" width="400">

<hr>

<h2>🗺️ Development Roadmap</h2>

<h3>Phase 1 — Core Testing ✅</h3>
<ul>
  <li>Endpoint validation</li>
  <li>Basic response handling</li>
</ul>

<hr>

<h3>Phase 2 — Security Analysis ✅</h3>
<ul>
  <li>Header integrity checks</li>
  <li>Information leakage detection</li>
  <li>Risk scoring system</li>
  <li>Console reporting</li>
  <li>JSON export</li>
</ul>

<hr>

<h3>Phase 3 — Advanced Detection (Planned)</h3>

<h4>Sensitive Field Pattern Detection</h4>

<ul>
  <li>Email addresses</li>
  <li>Password fields</li>
  <li>Authentication tokens</li>
  <li>Social Security Numbers (SSNs)</li>
</ul>

<p><strong>Priority:</strong> High<br>
<strong>Dependency:</strong> Builds on Phase 2 detection logic</p>

<hr>

<h2>🚀 Future Enhancements</h2>

<ul>
  <li>HTML report generation (visual dashboard)</li>
  <li>CI/CD integration (GitHub Actions)</li>
  <li>Authentication and authorization testing</li>
  <li>Historical result tracking</li>
  <li>Custom rule engine</li>
</ul>