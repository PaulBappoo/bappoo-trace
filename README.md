# Bappoo Trace

**Intent-vs-Execution Diagnostics for Vibe-Coded and Complex Business Logic Systems**

*Invented by Paul Bappoo*

---

## 📌 What Is Bappoo Trace?

**Bappoo Trace** is a design pattern for exposing the internal behaviour of complex systems by comparing:

- **The intended steps** — what the system is designed to do
- **The actual runtime behaviour** — what happened in real execution
- **The input and output data** for every step

It produces a **Dynamic Execution Checklist**: a visual, structured, real-time understanding of how workflows truly behave.

This pattern helps developers, support analysts, QA testers, and intelligent diagnostic agents debug, validate, and reason about complex workflows without reading source code or parsing logs.

---

## 🚀 Why Use Bappoo Trace?

Modern systems—especially **vibe-coded, low-code, config-heavy, and business-rule-driven systems**—suffer from opacity:

- Logic is scattered across configs, rules, scripts, services
- Documentation goes stale
- Logs are too granular
- Support teams cannot see what the system "thought" it was doing
- Developers spend time reconstructing intent from behaviour

**Bappoo Trace solves this by giving your system X-ray vision.**

---

## 🧠 Core Principles

### 1. The Intent Layer (The Playbook)

Define a full list of steps the system intends to execute.

**Example:**
- Locate Supplier
- Match Purchase Order(s)
- Match Line Items
- Apply Tolerance Rules
- Post or Park Invoice

Each step contains:
- `id`
- `title`
- `description`
- `phase`
- `expected_inputs`
- `expected_outputs`

### 2. Runtime Evaluation Layer

At runtime, each step receives a status:

| Status | Icon | Meaning |
|--------|------|---------|
| `COMPLETED` | ✓ | Success |
| `IN_PROGRESS` | …​ | Running |
| `FAILED` | ✗ | Error or deviation |
| `NOT_STARTED` | ○ | Pending |
| `SKIPPED` | ⤼ | Conditional bypass |

This produces a **"scorecard"** for the workflow run.

### 3. Input/Output Snapshot Layer

Every step records:

```json
"input": { ...data used at runtime... },
"output": { ...results, values, decisions... }
```

This allows you to see exactly what the system used and produced at each stage:
- validation results
- pricing calculations
- line-item matches
- API responses
- database lookups
- rule evaluations

### 4. Timestamps

Each step may include:
- `startedAt`
- `completedAt`
- `durationMs`

---

## 📦 JSON Structure Example

```json
{
  "operationId": "INV-12345",
  "operationType": "invoice_match",
  "phases": [
    {
      "name": "MATCHING",
      "steps": [
        {
          "id": "match_line_items",
          "title": "Match Line Items",
          "description": "Compare invoice lines with PO lines.",
          "status": "FAILED",
          "input": {
            "invoiceLines": 4,
            "poLines": 3
          },
          "output": {
            "matched": 3,
            "unmatched": ["line-4"],
            "error": "Line 4 has no corresponding PO line"
          },
          "startedAt": "2024-01-15T10:30:00Z",
          "completedAt": "2024-01-15T10:30:02Z"
        }
      ]
    }
  ]
}
```

---

## 🖥️ Example Use Cases

- Customer onboarding
- Supplier onboarding
- Invoice 3-way matching
- ETL / batch processing
- Trading logic (entries, fills, SL/TP logic)
- ERP workflows
- Pricing & margin engines
- Risk and compliance checks

---

## 🧩 Visual Panels

Typical **Bappoo Trace Panels** include:

- Grouped phases
- Coloured statuses
- Expandable step cards
- Intent descriptions
- Input/output snapshots
- Automatic refresh

Example images from live applications can be found in the `/examples` directory.

---

## 🙌 Attribution

If you implement or publish examples of this pattern, please credit:

**Bappoo Trace — by Paul Bappoo**

Attribution is voluntary but appreciated.

---

## 📄 License

MIT for examples and docs.

The "Bappoo Trace" name refers to this specific technique.

---

## 🤝 Contributing

Contributions, examples, and implementations are welcome! Please open an issue or pull request.

---

*Built to bring transparency to vibe-coded systems and give developers the X-ray vision they deserve.*
