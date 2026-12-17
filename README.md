# Sentinel Fraud Intelligence — runnable prototype

A static investigator workbench for transaction triage. It combines explainable risk signals, mock policy evidence retrieval and a cited investigation draft in one browser UI. The demo is published on GitHub Pages; scoring and retrieval run in the browser.

> **Demo only:** the transactions and merchants come from a public synthetic dataset. Policy excerpts and investigator recommendations are fictional. The score is a hand-authored heuristic, not a trained or validated fraud model. The prototype does not authorize, block, reverse or dispute payments. Do not use it with real customer or payment data.

## Architecture and flow

### Architecture diagram

The files that make up the app, the logic in `engine.js`, and what the browser shows. There is no server code: everything below the static host runs in the analyst's browser.

```mermaid
flowchart TB
    subgraph Data["Data files, prepared offline"]
        UP["Upstream CC0 dataset<br/>card-transactions-sql-dataset"]
        CSV[("data/transactions.csv<br/>2,165 synthetic rows")]
        POL[("data/policies.json<br/>3 fictional policy excerpts")]
    end

    subgraph Host["Static host, GitHub Pages or python3 -m http.server"]
        direction LR
        HTML["index.html and style.css"]
        APP["app.js<br/>page state and events"]
    end

    subgraph Engine["engine.js, shared logic"]
        LOAD["loadDemoData<br/>fetch CSV and JSON"]
        PARSE["parseTransactionsCsv<br/>headers, ids, numbers, status, time"]
        SCORE["scoreTransaction<br/>signals, 0 to 99 score, risk band"]
        MATCH["Policy evidence<br/>tag overlap with signals"]
        REC["Recommendation and summary"]
        ROW["renderTransactionRow<br/>escapeHtml"]
    end

    subgraph UI["Browser UI"]
        AN(["Investigator"])
        TABLE["Review table<br/>search, risk filter, top 100 by score"]
        METRICS["Metric cards and signal counts"]
        CASE["Investigation modal<br/>signals, evidence, dispute outcome, next step"]
        COPY["Copy summary<br/>clipboard draft"]
        EXP["Export<br/>sentinel-source-transactions.csv"]
    end

    subgraph Checks["Checks on every push and pull request"]
        direction LR
        GHA["GitHub Actions<br/>Node 22, npm test"]
        TEST["tests/engine.test.js<br/>node --test"]
    end

    UP -. "joined and pseudonymized, see data/SOURCE.md" .-> CSV
    HTML --> APP
    APP --> LOAD
    CSV --> LOAD
    POL --> LOAD
    LOAD --> PARSE
    PARSE --> SCORE
    LOAD -- "policies" --> MATCH
    SCORE --> MATCH
    SCORE --> REC
    SCORE --> ROW
    ROW --> TABLE
    SCORE --> METRICS
    SCORE -- "all rows" --> EXP
    AN --> TABLE
    TABLE -- "click a row" --> CASE
    MATCH --> CASE
    REC --> CASE
    CASE --> COPY
    GHA --> TEST
    Engine -. "same functions imported by the tests" .-> TEST
```

The two data files are plain static files: the transactions were joined and pseudonymized from a public CC0 dataset before they were committed, and the policies are fictional. `app.js` asks `engine.js` to fetch and validate both files, then scores every transaction in the browser. Each score carries its signals, the policies whose tags overlap those signals, and a recommendation, which feed the review table, the metric cards, the investigation modal and the CSV export. The tests import the same `engine.js` functions, so CI checks exactly the logic the page runs.

### Step-by-step flow

What happens from opening the page to an investigator reading a case.

```mermaid
flowchart TD
    S(["Start: investigator opens the page"]) --> F["loadDemoData fetches transactions.csv and policies.json"]
    F --> D1{"Both files fetched?"}
    D1 -- "no" --> ERR(["Error row: open through GitHub Pages or a local HTTP server"])
    D1 -- "yes" --> P["Check CSV headers, ids, numbers, status and timestamps, and the policy schema"]
    P --> D2{"Every row and policy valid?"}
    D2 -- "no" --> ERR
    D2 -- "yes" --> SC["Add points for amount vs prior median, 1-hour velocity, shared device, cross-border, recent disputes"]
    SC --> CAP["Cap the score at 99"]
    CAP --> D3{"Score 60 or more?"}
    D3 -- "yes" --> HI["High: escalate for human review"]
    D3 -- "no" --> D4{"Score 35 or more?"}
    D4 -- "yes" --> MED["Medium: verify customer context"]
    D4 -- "no" --> LOW["Low: continue standard monitoring"]
    HI --> EV["Attach policies whose tags overlap the signals"]
    MED --> EV
    LOW --> EV
    EV --> T["Show the review table, highest score first"]
    T -- "investigator clicks a row" --> M["Investigation modal: signals, evidence, dispute outcome, next step"]
    M --> OUT(["Copy the summary as a draft, no payment action taken"])
```

If either file cannot be fetched or any row fails validation, loading stops and the table shows one error row instead of partial data. The score bands are fixed demo thresholds: 60 and above is high, 35 to 59 is medium, below 35 is low. A transaction with recent dispute history gets a note that the history is context, not proof, and recorded dispute outcomes are shown in the modal but never feed the score.

## Open the hosted demo

The live demo runs on GitHub Pages:

[Sentinel Fraud Intelligence](https://adharsha07.github.io/sentinel-fraud-intelligence/)

## Run locally

Requires Python 3.10+ for its built-in static file server; there are no package dependencies.

```sh
git clone https://github.com/Adharsha07/sentinel-fraud-intelligence.git
cd sentinel-fraud-intelligence
python3 -m http.server 8000
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000). Stop with `Ctrl+C`.

## QA

Run `npm test` from the repository root. The dependency-free Node test suite checks CSV schema and records, risk explanations and policy matching, that post-transaction dispute outcomes do not affect scores, and the shared data-loading/table-row rendering helpers. GitHub Actions runs the same command on every push and pull request. These checks cover demo behavior and data shape; they do not validate fraud prediction quality or production use.

## What you can try

- Filter and search the transaction review table, sorted by explainable risk score.
- Open any transaction to see the signals that contributed to its score.
- Review policy excerpts selected by overlapping signal tags; each excerpt carries a demo source ID and title.
- Copy a concise investigation draft or export the synthetic transaction list as CSV.

## Demo data

- `data/transactions.csv` contains all 2,165 transactions from the [Card Transactions synthetic fraud dataset](https://github.com/goktugozdem2/card-transactions-sql-dataset). The upstream repo publishes 2,165 transaction rows, 200 accounts, 25 merchants and 76 chargeback records; its `LICENSE` dedicates the work to the public domain under CC0 1.0.
- `data/policies.json` contains three fictional policy excerpts tagged for retrieval. They are examples, not bank policy.
- `data/SOURCE.md` documents the source files, transformations and field limits. Account email and IP fields were excluded. The source does not provide transaction currency or payment channel, so the app displays source amount units and does not score on channel.
- The upstream data is synthetic. A recorded dispute is not a complete fraud label, so dispute outcomes are shown only as post-transaction context and are excluded from the heuristic score.

## How scoring works

The browser adds weighted points for amount relative to the account's prior median, one-hour authorization velocity, a device shared across accounts, cross-border activity and prior dispute history. The UI shows the resulting 0–99 score and each contributing reason. Risk bands are low (<35), medium (35–59) and high (60+). These thresholds and weights are illustrative. Transaction outcomes recorded after the event are not score inputs.

Policy evidence is selected from the local JSON file by overlap between signal tags and policy tags. The investigator draft includes the evidence identifiers and suggested next step. It is an aid for human review and takes no financial action.

## Architecture path toward AWS

This static app is a front-end prototype. A production design could move the scoring and data access behind managed services while preserving human review:

- Ingestion: payment processor events through Amazon MSK or Kinesis Data Streams, with schema and idempotency checks.
- Storage: encrypted S3 lake zones plus a governed transaction store such as Aurora or DynamoDB, depending on access patterns.
- Detection: versioned SageMaker model endpoint combined with separately auditable rules; log features, model version and explanations.
- Evidence: approved policies in S3, indexed in Amazon OpenSearch Serverless or Bedrock Knowledge Bases with document version, access controls and citations.
- Orchestration: Step Functions for repeatable case workflow; Bedrock agents only for bounded evidence gathering and report drafting.
- Operations: investigator approval gates, immutable CloudTrail/audit records, least-privilege IAM, KMS encryption, PII minimization and model drift/quality monitoring.

Do not connect this prototype directly to a payment action. A production rollout needs institution-specific validation, security review, compliance approval, representative evaluation data, bias and drift monitoring, and explicit investigator controls.