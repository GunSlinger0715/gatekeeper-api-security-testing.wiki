<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Project GateKeeper - Architecture</title>

    <style>
        body {
            background-color: #0f1117;
            color: #e6edf3;
            font-family: Arial, sans-serif;
            margin: 40px;
            line-height: 1.6;
        }

        h1 {
            color: #58a6ff;
            border-bottom: 2px solid #30363d;
            padding-bottom: 10px;
        }

        h2 {
            color: #79c0ff;
            margin-top: 40px;
        }

        code {
            background-color: #161b22;
            padding: 2px 6px;
            border-radius: 4px;
            color: #ff7b72;
        }

        pre {
            background-color: #161b22;
            padding: 15px;
            border-radius: 6px;
            overflow-x: auto;
            border: 1px solid #30363d;
        }

        .section {
            margin-bottom: 40px;
        }

        .highlight {
            color: #3fb950;
            font-weight: bold;
        }

        ul {
            margin-left: 20px;
        }

        .pipeline {
            background-color: #161b22;
            border-left: 4px solid #58a6ff;
            padding: 15px;
            margin-top: 15px;
        }
    </style>
</head>

<body>

    <h1>Project GateKeeper Architecture</h1>

    <div class="section">
        <h2>Overview</h2>

        <p>
            Project GateKeeper is a modular API security analysis framework
            designed to combine deterministic security validation with structured
            risk analysis and extensible intelligent detection capabilities.
        </p>

        <p>
            The framework blends traditional API testing methodologies with
            lightweight security analysis to identify vulnerabilities,
            misconfigurations, information leakage, and sensitive data exposure
            within API responses.
        </p>
    </div>

    <div class="section">
        <h2>Detection Pipeline</h2>

        <div class="pipeline">
            API Response<br>
            ↓<br>
            Security Analysis<br>
            ↓<br>
            Structured Findings Generation<br>
            ↓<br>
            Severity-Based Scoring<br>
            ↓<br>
            Risk Classification<br>
            ↓<br>
            Terminal Output / Reporting
        </div>
    </div>

    <div class="section">
        <h2>Structured Findings Model</h2>

        <p>
            GateKeeper standardizes security detections using a centralized
            structured findings model.
        </p>

<pre>
{
    "finding": "Information Leakage",
    "severity": "MEDIUM",
    "details": "Server header exposed: cloudflare"
}
</pre>

        <p>
            This architecture allows:
        </p>

        <ul>
            <li>Centralized severity scoring</li>
            <li>Consistent reporting output</li>
            <li>Future AI-assisted analysis integration</li>
            <li>Structured JSON exports</li>
            <li>Scalable detection expansion</li>
        </ul>
    </div>

    <div class="section">
        <h2>Scoring Engine</h2>

        <p>
            GateKeeper uses a weighted severity scoring engine to calculate
            overall API security posture.
        </p>

        <ul>
            <li><span class="highlight">LOW</span> - Minor security concerns</li>
            <li><span class="highlight">MEDIUM</span> - Moderate risk findings present</li>
            <li><span class="highlight">HIGH</span> - Significant security weaknesses detected</li>
            <li><span class="highlight">CRITICAL</span> - Severe exposure or exploitation risk</li>
        </ul>

        <p>
            Risk scores are dynamically calculated based on structured finding
            severity and detection frequency.
        </p>
    </div>

    <div class="section">
        <h2>Module Responsibilities</h2>

        <ul>
            <li><code>security.py</code> - Core detection and validation logic</li>
            <li><code>output.py</code> - Terminal formatting and rendering</li>
            <li><code>token_analysis.py</code> - JWT and token anomaly analysis</li>
            <li><code>test_endpoints.py</code> - Endpoint execution orchestration</li>
        </ul>
    </div>

    <div class="section">
        <h2>Future Roadmap</h2>

        <ul>
            <li>AI-assisted finding correlation</li>
            <li>Advanced attack pattern recognition</li>
            <li>OWASP API Top 10 coverage expansion</li>
            <li>Enhanced reporting and dashboards</li>
            <li>CI/CD integration pipelines</li>
            <li>Config-driven rule management</li>
            <li>Intelligent anomaly detection</li>
        </ul>
    </div>

</body>
</html>