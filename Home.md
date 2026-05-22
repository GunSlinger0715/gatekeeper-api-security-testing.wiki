<h2>🛡️ Project GateKeeper</h2>

<hr>

<h2>🔐 Overview</h2>

<p>
GateKeeper is a modular API security analysis framework designed to evaluate REST endpoints for common security weaknesses.
It combines <strong>functional validation</strong> with <strong>structured security analysis</strong> to provide actionable insights into API security posture.
</p>

<p>The framework performs automated checks for:</p>

<ul>
  <li>Data exposure</li>
  <li>Information leakage</li>
  <li>Security header integrity</li>
  <li>Header strength validation</li>
  <li>Security posture scoring and reporting</li>
</ul>

<p>
GateKeeper produces both <strong>human-readable console output</strong> and <strong>structured JSON findings</strong> for further analysis and future intelligence correlation workflows.
</p>

<hr>

<h2>🎯 Objectives</h2>

<ul>
  <li>Identify security misconfigurations in API responses</li>
  <li>Detect potential data exposure and information leakage risks</li>
  <li>Enforce best practices for HTTP security headers</li>
  <li>Provide a standardized security posture scoring model</li>
  <li>Enable extensible structured security testing for future enhancements</li>
</ul>

<hr>

<h2>🧱 Architecture</h2>

<p>
GateKeeper follows a layered modular platform architecture designed around
specialized security intelligence subsystems, centralized orchestration,
structured reporting, and scalable findings analysis pipelines.
</p>

<p>
Recent architectural evolution introduced centralized orchestration lifecycle handling and operational telemetry aggregation, enabling GateKeeper to evolve from a traditional testing utility into an explainable security intelligence platform.
</p>

<p>
The platform separates responsibilities into distinct architectural layers,
including testing, orchestration, security intelligence, reporting,
configuration management, and structured export handling.
</p>

<img src="https://github.com/user-attachments/assets/7eac559a-0da8-4bc9-acc1-73ee4ee6e9c2" alt="GateKeeper Architecture" width="800">

<h3>🔷 Layered Execution Flow</h3>
<ul>
  <li><strong>Testing Layer</strong> → Executes validation and security test scenarios against API endpoints.</li>
  
  <li><strong>Core Orchestration Layer</strong> → Coordinates request handling, findings aggregation, and subsystem execution flow.</li>
  
  <li><strong>Security Intelligence Layer</strong> → Performs exposure analysis, token analysis, header validation, authorization checks, and risk scoring.</li>
  
  <li><strong>Reporting Layer</strong> → Renders structured findings, security scores, and exportable analysis results.</li>
  
  <li><strong>Configuration Layer</strong> → Centralizes platform settings, environment variables, colors, and protected endpoint configuration.</li>
  
  <li><strong>Export / Results Layer</strong> → Produces structured JSON output for reporting, integrations, and future Heimdall visualization support.</li>
</ul>
<hr>

<h3>📦 Structured Findings Model</h3>

<p>
GateKeeper uses a centralized structured findings model to preserve consistent security intelligence across subsystems.
Each finding includes:
</p>

<ul>
  <li><strong>finding</strong> — classification of the issue</li>
  <li><strong>severity</strong> — weighted risk level</li>
  <li><strong>details</strong> — contextual evidence and analysis details</li>
</ul>

<p>This architecture enables:</p>

<ul>
  <li>Consistent scoring</li>
  <li>Structured reporting</li>
  <li>Subsystem trust propagation</li>
  <li>Scalable detection expansion</li>
  <li>Future intelligence correlation workflows</li>
</ul>

<hr>

<h3>🧩 Component Responsibilities</h3>

<ul>
  <li>
    <strong>tests/</strong><br>
    Executes API requests and triggers structured security analysis workflows
  </li>

  <li>
    <strong>security.py</strong><br>
    Contains structured security analysis logic including:
    <ul>
      <li>Data exposure analysis</li>
      <li>Information leakage analysis</li>
      <li>Security header validation</li>
      <li>Header strength analysis</li>
      <li>Trust-boundary validation</li>
    </ul>
  </li>

  <li>
    <strong>output.py</strong><br>
    Handles:
    <ul>
      <li>Structured findings presentation</li>
      <li>Security posture scoring</li>
      <li>Console reporting</li>
      <li>Summary aggregation</li>
      <li>JSON export support</li>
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

<p>Validates presence, configuration, and strength of key security headers:</p>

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

<p>
Each endpoint is evaluated using a structured security posture scoring model designed to assess overall API security health based on cumulative findings and severity-weighted analysis.
</p>

<h3>Scoring Logic</h3>

<ul>
  <li>Starting Score: <strong>100</strong></li>

  <li>
    Deductions are applied based on:
    <ul>
      <li>Structured finding severity</li>
      <li>Information leakage findings</li>
      <li>Missing security headers</li>
      <li>Misconfigured security headers</li>
      <li>Sensitive data exposure findings</li>
      <li>Token anomaly analysis</li>
      <li>Header strength weaknesses</li>
    </ul>
  </li>
</ul>

<p>
GateKeeper uses severity-weighted scoring to model overall API security posture.
Higher scores indicate stronger defensive posture and reduced exposure risk.
</p>

<hr>

<h3>🛡️ Risk Classification</h3>

<table>
  <tr>
    <th>Score Range</th>
    <th>Risk Level</th>
    <th>Color</th>
  </tr>

  <tr>
    <td>90–100</td>
    <td>LOW RISK</td>
    <td>🟩 Green</td>
  </tr>

  <tr>
    <td>70–89</td>
    <td>MEDIUM RISK</td>
    <td>🟨 Yellow</td>
  </tr>

  <tr>
    <td>40–69</td>
    <td>HIGH RISK</td>
    <td>🟧 Orange</td>
  </tr>

  <tr>
    <td>0–39</td>
    <td>CRITICAL</td>
    <td>🟥 Red</td>
  </tr>
</table>

<h3>Scoring Interpretation</h3>

<p>
GateKeeper currently uses a weighted security posture scoring model based on structured findings severity and endpoint analysis results.
Scoring thresholds and risk classifications are actively evolving as the framework architecture matures.
</p>

<hr>

<h2>📡 Operational Telemetry Engine</h2>

<p>
GateKeeper now includes a centralized operational telemetry system designed to aggregate, summarize, and evaluate API security execution behavior across test runs.
</p>

<p>
The telemetry engine enables GateKeeper to transition from isolated endpoint validation into platform-level operational intelligence and execution-state awareness.
</p>

<h3>Current Telemetry Capabilities</h3>

<ul>
  <li>Centralized execution aggregation</li>
  <li>Endpoint execution tracking</li>
  <li>Success / failure telemetry</li>
  <li>Timeout detection and resilience tracking</li>
  <li>Security score aggregation</li>
  <li>Risk-level classification aggregation</li>
  <li>System stability evaluation</li>
  <li>Structured operational reporting</li>
</ul>

<h3>Operational Summary Output</h3>

<p>
GateKeeper now produces a centralized operational execution summary at the conclusion of security analysis workflows.
This allows operators to evaluate overall platform execution health rather than relying solely on isolated endpoint findings.
</p>

<img width="1048" height="1345" alt="Screenshot 2026-05-22 114756" src="https://github.com/user-attachments/assets/29dae33b-8d88-4b16-b010-b951a79c05e9" />

<p>
The telemetry architecture is designed to support future behavioral analysis, historical correlation, execution baselining, and Heimdall visualization workflows.
</p>

<h2>🖥️ Output & Reporting</h2>

<h3>Console Output</h3>

<ul>
  <li>
    Structured findings presentation:
    <ul>
      <li>✅ Green → LOW RISK</li>
      <li>⚠️ Yellow → MEDIUM RISK</li>
      <li>🟧 Orange → HIGH RISK</li>
      <li>❌ Red → CRITICAL</li>
    </ul>
  </li>
</ul>

<hr>

<h3>JSON Export</h3>

<p>
GateKeeper exports structured operational telemetry and security analysis data for automation, auditing, orchestration workflows, and future intelligence-driven analysis pipelines.
</p>

<img src="https://github.com/user-attachments/assets/b902d1c5-ae1f-4000-9762-174595204d24" width="400">

<p><strong>Example:</strong></p>

<p>
The export architecture now supports centralized operational summary metrics, risk aggregation, and future execution-state intelligence workflows.
</p>

<img src="https://github.com/user-attachments/assets/9c120bb9-a9a8-4a5d-9068-f3e998db353b" width="400">

<hr>

<h2>🗺️ Development Roadmap</h2>

<h3>Phase 1 — Core Validation ✅</h3>

<ul>
  <li>Endpoint validation</li>
  <li>Basic response handling</li>
</ul>

<hr>

<h3>Phase 2 — Structured Security Analysis ✅</h3>

<ul>
  <li>Security header integrity checks</li>
  <li>Header strength validation</li>
  <li>Information leakage analysis</li>
  <li>Structured findings architecture</li>
  <li>Security posture scoring</li>
  <li>Console reporting</li>
  <li>JSON export</li>
  <li>GitHub Actions CI integration</li>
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

<p>
<strong>Priority:</strong> High<br>
<strong>Dependency:</strong> Builds on structured findings and analysis workflows
</p>

<hr>

<h2>🚀 Future Enhancements</h2>

<ul>
  <li>HTML report generation (visual dashboard)</li>
  <li>CI/CD workflow refinement and regression validation</li>
  <li>Authentication and authorization testing</li>
  <li>Historical result tracking</li>
  <li>Custom rule engine</li>
  <li>Assisted finding correlation and intelligence aggregation</li>
  <li>Behavioral API telemetry analysis</li>
  <li>Operational telemetry dashboards</li>
  <li>Execution history correlation</li>
  <li>Behavioral anomaly detection</li>
  <li>Heimdall visualization engine</li>
  <li>Platform-wide execution baselining</li>
  <li>Adaptive risk intelligence modeling</li>
</ul>