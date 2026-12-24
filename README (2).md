# Autonomous Security Triage: Agentic Prototype & Commercial Unit Economics

An interactive product engineering and commercial modeling showcase built for **AI-Native Security Platforms** operating across **cloud, hybrid, and sovereign on-premises** environments.

This repository accompanies the live GitHub Pages interactive demo (`index.html`), illustrating a **first-principles Principal Product Manager** workflow:
1. **Working backwards from the SOC practitioner** using an API-backed Python coding-agent prototype with deterministic guardrails.
2. **Validating commercial viability** by linking ICP adoption, packaging (seat vs. usage vs. hybrid), and LLM inference cost-to-serve directly to gross margin.

---

## 1. System Architecture & Residency Design

Enterprise and sovereign security buyers (governments, Tier-1 banks, critical infrastructure) enforce strict data residency, identity, and human-in-the-loop boundaries. The prototype models a dual-mode routing architecture:

```
+-------------------------------------------------------------------+
|                     SOC Alert Ingestion Layer                     |
|         (SIEM / XDR / Identity Risk Webhook + Sanitizer)          |
+---------------------------------+---------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|               Authenticated Enrichment & Tool Plane               |
|  - Entra ID / MS Graph (OAuth2 Cert Assertion + 401 Self-Heal)    |
|  - Asset Criticality & Threat Intel Lookup (Exponential Backoff)  |
|  - Untrusted Log Field Stripping (Prompt-Injection Neutralizer)   |
+---------------------------------+---------------------------------+
                                  |
                 +----------------+----------------+
                 |                                 |
                 v                                 v
+---------------------------------+ +-------------------------------+
|   Sovereign / On-Prem Mode      | |   Hybrid Cloud Mode           |
|   - Local vLLM / Small LM       | |   - Private Endpoint Inference|
|   - Zero External Egress        | |   - Regional Data Boundary    |
+----------------+----------------+ +---------------+---------------+
                 |                                 |
                 +----------------+----------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|               Human-in-the-Loop Execution Gate                    |
|  - Structured JSON Triage + Risk Score + Least-Privilege Diff     |
|  - Practitioner Approval Required Before Token/Role Revocation    |
+-------------------------------------------------------------------+
```

### Key Engineering & Security Controls
* **Authenticated API Resilience:** Handles short-lived OAuth2 bearer tokens with automatic `401 Unauthorized` refresh retries and bounded timeouts (`httpx.AsyncClient`).
* **Prompt-Injection Defense:** Separates trusted identity metadata from untrusted user-controlled log fields (e.g., `User-Agent`, request headers) before model reasoning.
* **Deterministic Guardrails:** High-impact containment actions (revoking refresh tokens, disabling service principals) emit a reviewable remediation diff and require explicit practitioner sign-off.

---

## 2. Ideal Customer Profile (ICP) & Discovery Assumptions

| Dimension | Target ICP (Strong Fit) | Poor-Fit Accounts (Deprioritize) |
| :--- | :--- | :--- |
| **Organization Profile** | Regulated enterprises, financial institutions, telecoms, and public-sector agencies with **15,000–150,000+ monthly security alerts**. | SMBs with low alert volume (<3,000/mo) or organizations without a dedicated SOC/security engineering function. |
| **Primary Practitioner** | Tier-2/Tier-3 SOC Analysts & Detection Engineers bottlenecked by manual identity/log enrichment. | Teams looking for a turnkey MSSP replacement rather than a practitioner-controlled platform. |
| **Economic Buyer** | CISO, VP of Security Operations, or Head of Cyber Defense Engineering with budget tied to MTTR reduction and analyst capacity. | Procurement teams benchmarking solely on raw per-seat license discounts without telemetry volume context. |
| **Deployment Constraint** | Requires **hybrid or sovereign/air-gapped inference** with strict identity (Entra/OIDC) and audit logging. | Pure consumer SaaS environments with zero data-residency or audit-trail requirements. |

---

## 3. First-Principles Commercial & Gross Margin Model

The interactive **Unit Economics Simulator** in `index.html` stress-tests three packaging structures against inference token/API cost-to-serve and fixed sovereign support overhead:

1. **Hybrid Packaging (`$4,000/mo` base + `$0.08/triage`):** Protects baseline infrastructure/support costs via platform commitment while aligning variable inference spend with alert volume.
2. **Flat Seat-Based (`$250/analyst/mo`):** Predictable for buyers, but exposes gross margin to negative leverage if alert volume spikes or heavy reasoning models are invoked on every L1 alert.
3. **Pure Consumption (`$0.14/triage`):** Low friction for pilot adoption, but creates revenue volatility for low-volume accounts unless paired with minimum commits.

### Executive Investment Gates
* **BUILD & SCALE:** Gross Margin `>= 65%` and ARR `>= $1.5M` across validated ICP accounts.
* **REVISE PACKAGING / ROUTING:** Gross Margin between `40%` and `64.9%` — trigger tiered model routing (distilled local SLM for L1 triage, frontier model escalation only for high-risk alerts) or volume tier caps.
* **STOP / RE-ARCHITECT:** Gross Margin `< 40%` — unit economics fail SaaS hurdle rates at scale.

---

## 4. Local Python Agent Setup (Quickstart)

To run the companion Python enrichment prototype locally against an authenticated API or local OpenAI-compatible endpoint (such as `vLLM` or `LM Studio`):

### Prerequisites
* Python 3.11+
* `httpx` and `pydantic`

### Installation & Execution
```bash
# 1. Create virtual environment and install dependencies
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install httpx pydantic

# 2. Configure environment variables
export GRAPH_BASE="https://graph.microsoft.com/v1.0"
export SOVEREIGN_LLM_ENDPOINT="http://localhost:1234/v1/chat/completions"
export ENTRA_CLIENT_ID="<your-app-client-id>"
export ENTRA_TENANT_ID="<your-tenant-id>"

# 3. Run the prototype agent script
python agent_triage.py
```

### Example Python Enrichment Snippet (`agent_triage.py`)
```python
import asyncio
import httpx

GRAPH_BASE = "https://graph.microsoft.com/v1.0"

def sanitize_telemetry(raw: dict) -> dict:
    """Strip untrusted free-text headers to mitigate indirect prompt injection."""
    allowed_keys = {"id", "displayName", "userPrincipalName", "roleTemplateId"}
    return {
        "value": [
            {k: v for k, v in item.items() if k in allowed_keys}
            for item in raw.get("value", [])
        ]
    }

async def fetch_identity_context(user_id: str, token_mgr) -> dict:
    headers = {"Authorization": f"Bearer {await token_mgr.get_valid_token()}"}
    async with httpx.AsyncClient(timeout=5.0) as client:
        resp = await client.get(f"{GRAPH_BASE}/users/{user_id}/memberOf", headers=headers)
        if resp.status_code == 401:
            headers["Authorization"] = f"Bearer {await token_mgr.force_refresh()}"
            resp = await client.get(f"{GRAPH_BASE}/users/{user_id}/memberOf", headers=headers)
        resp.raise_for_status()
        return sanitize_telemetry(resp.json())
```

---

## 5. Deploying to GitHub Pages

1. Commit `index.html` and `README.md` to the root of your public GitHub repository (`main` branch).
2. Navigate to **Settings -> Pages -> Build and deployment**.
3. Under **Source**, select **Deploy from a branch**, pick `main` and `/ (root)`, and click **Save**.
4. Access the live interactive demo at `https://<your-username>.github.io/<repo-name>/`.
