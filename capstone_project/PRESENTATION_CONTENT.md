# AI Decision Engine - Pune EV SUV Plant
## Presentation Content for Capstone Project

**Team:** Neural Newbies | Capstone Project 2026  
**Use Case:** Afternoon Line Breakdown (Use Case 3)

---

# Slide-by-Slide Content

Copy each section into your PowerPoint. Speaker notes are included for each slide.

---

## Slide 1: Title

**Title:** AI Decision Engine - Pune EV SUV Plant  
**Subtitle:** Intelligent Production Scheduling for Line Breakdown Scenarios  
**Team:** Neural Newbies | Capstone Project 2026

**Speaker Notes:** "Today we present an AI-powered decision engine that helps plant managers respond to assembly line breakdowns in seconds instead of hours."

---

## Slide 2: Problem Statement

**Title:** The Challenge

**Bullets:**
- Robot malfunction on HighRange/MediumRange assembly line at 3:45 PM
- Production stops on affected line; capacity lost
- Plant manager must decide: repair urgency, reallocation, inventory impact, workforce, supplier risk
- Manual planning: 4+ hours; reactive response; missed optimal window

**Speaker Notes:** "When a robot breaks down, every minute counts. Our system answers: How urgent? Where to reallocate? Do we have parts? Do we need overtime? Are suppliers at risk?"

---

## Slide 3: Our Solution

**Title:** AI Decision Engine - 60-Second Analysis

**Bullets:**
- **Rule Engine** - Deterministic threshold checks (no AI guessing)
- **ML Models** - Breakdown risk per line, delay risk, supplier scores
- **6 AI Agents** - Line Health, Production, Inventory, Workforce, Supply Chain + Decision Orchestrator
- **Decision Log** - Full traceability for audit

**Speaker Notes:** "We combine strict rules, predictive ML, and 6 specialized AI agents powered by Azure OpenAI GPT-5.1. Everything is logged for compliance."

---

## Slide 4: Architecture Overview

**Title:** System Architecture

**Content:** Use the architecture diagram from Section "Architecture Diagrams" below. Export from [Mermaid Live Editor](https://mermaid.live) as PNG and insert into this slide.

**Key Flow (add as bullets):**
1. Input: 2 Excel files (simulation + master data)
2. Build Context: 200 scenario records + 9 master tables
3. Rule Engine: 7 rules (machine health, breakdown, inventory, semiconductor, overload, workforce)
4. ML Models: Breakdown prediction, delay risk, supplier scoring
5. AI Agents: 6 specialists + orchestrator (Azure OpenAI)
6. Output: Recommendations + Decision Log

---

## Slide 5: Capacity Formulas (Mandatory)

**Title:** Capacity Calculation - OEE-Based

**Formulas:**
- Effective_Capacity = Capacity × (OEE / 100)
- Actual_Production = Capacity × (OEE/100) × (Utilization/100)
- Spare_Capacity = Capacity × (OEE/100) × (1 − Utilization/100)
- Units_Lost = Capacity × (OEE/100) × (Utilization/100) × (MTTR/24)

**Speaker Notes:** "All impact metrics use these exact formulas. MTTR in hours; outage duration via MTTR/24."

---

## Slide 6: Breakdown Scenarios

**Title:** Single-Line Breakdown (5 Cases)

**Content:**
- L1: HighRange_Line1
- L2: HighRange_Line2
- M1: MedRange_Line1
- M2: MedRange_Line2
- M3: MedRange_Line3

**Impact Table (example columns):** Units Lost | Affected Line Capacity | Remaining HR (full) | Remaining HR (spare) | Est. Repair (MTTR)

**Speaker Notes:** "User selects which line breaks. System recalculates impact, remaining capacity, and recommendations for that scenario."

---

## Slide 7: Multi-Agent AI

**Title:** 6 Specialized Agents + Orchestrator

**Agents:**
1. **Line Health Analyst** - OEE, MTTR, breakdown assessment
2. **Production Planner** - Line reallocation, capacity planning
3. **Inventory Controller** - Stock impact, reorder needs
4. **Workforce Coordinator** - Shift reallocation, overtime
5. **Supply Chain Monitor** - Supplier risk, component availability
6. **Decision Orchestrator** - Integrates all, final 5 recommendations

**Speaker Notes:** "Each agent gets rules + ML + master data. Azure OpenAI GPT-5.1 powers reasoning. Orchestrator synthesizes into prioritized actions."

---

## Slide 8: Data Foundation

**Title:** Data Sources

**Source 1 - Simulation (Expanded):**
- Train/Validation/Test: 1000 records
- Columns: Assembly_Line, Machine_Uptime_%, Inventory_Status_%, Semiconductor_Availability, etc.

**Source 2 - Master:**
- Assembly_Line_Master (5 lines), Shift_Master, Supplier_Master, Order_Data, Inventory_Master, KPI_Summary, Event_Line_Breakdown

**Speaker Notes:** "We use 100% of available data. Scenario data tells us what happened; master data gives capacities, lead times, targets."

---

## Slide 9: ML Models

**Title:** Predictive Models

**Breakdown Prediction:**
- RandomForestClassifier (or heuristic)
- Features: Machine_Uptime_%, Worker_Availability_%, Defect_Rate_%, Energy_Consumption
- Output: Probability per line (HIGH/MEDIUM/LOW)

**Delay Prediction:**
- GradientBoostingRegressor (or heuristic)
- Features: Inventory_Status_%, Machine_Uptime_%, Worker_Availability_%, Defect_Rate_%
- Output: Delay risk % per line

**Supplier Risk:**
- Heuristic: Reliability − (Lead_Time × 1.5), score 0-100

---

## Slide 10: Rule Engine

**Title:** 7 Deterministic Rules

| Rule                   | Threshold          | Action               |
| ---------------------- | ------------------ | -------------------- |
| Low Machine Health     | Uptime < 75%       | DISPATCH_MAINTENANCE |
| Line Breakdown         | Event detected     | DISPATCH_MAINTENANCE |
| Demand Spike           | Peak > avg + 2×std | INCREASE_SHIFT       |
| Low Inventory          | Inventory < 70%    | RAISE_SUPPLY_ALERT   |
| Semiconductor Risk     | >30% delayed       | SWITCH_SUPPLIER      |
| Line Overload          | Utilization > 95%  | REALLOCATE_LINE      |
| Workforce Below Target | Workers < 92%      | INCREASE_SHIFT       |

---

## Slide 11: MTTR Sensitivity

**Title:** Repair Time Sensitivity

**Tier:** Short (≤4h) | Full Day (≤24h) | Multi-Day (>24h)

**Logic:**
- Units lost = f(MTTR); Recovery days = Units_Lost / Remaining_Spare_Capacity
- Orders at risk: Only when dispatch date < recovery_complete + 4 days
- Overtime: Required when MTTR > 8h (units lost exceeds same-day spare)

---

## Slide 12: Demo Flow

**Title:** Live Demonstration

1. Select breakdown line (L1/L2/M1/M2/M3)
2. Choose MTTR (2h / 24h / 48h or master data)
3. Click "Run Full Analysis"
4. View: Scenario Impact table, Rule Engine, ML Predictions, Recommendations, Agent Analysis, Decision Log

---

## Slide 13: Key Results

**Title:** Value Delivered

- **Speed:** 60 seconds vs 4 hours manual
- **Traceability:** Every recommendation linked to rules, ML, KPI impact
- **Explainability:** Agent reasoning + summary per agent
- **Accuracy:** Capacity formulas, 2-decimal formatting, line-wise delay risk

---

## Slide 14: Technology Stack

**Title:** Tech Stack

- **UI:** Streamlit
- **AI:** Azure OpenAI GPT-5.1-chat
- **ML:** scikit-learn (RandomForest, GradientBoosting)
- **Data:** Pandas, Excel (2 files)
- **Language:** Python 3.11+

---

## Slide 15: Thank You / Q&A

**Title:** Thank You

**Contact:** [Your details]  
**Repo:** https://github.com/shubhamiiitdwd/Capstone_Project2

---

# Architecture Diagrams

Copy each Mermaid block into [Mermaid Live Editor](https://mermaid.live) to export as PNG or SVG for your PowerPoint.

---

## Diagram 1: Full Architecture (Detailed)

```mermaid
flowchart TB
    subgraph Input [Input Data]
        Excel1[Pune_EV_SUV_Plant_Simulation_Data_Expanded.xlsx]
        Excel2[Pune_EV_SUV_Plant_Simulation_Data.xlsx]
    end

    subgraph Loader [Data Loader]
        EnhancedLoader[EnhancedDataLoader]
    end

    subgraph Step1 [Step 1: Build Context]
        BuildContext["_build_context()"]
        Context["context dict: line_master, shift_master, order_book, suppliers, scenario_impact"]
    end

    subgraph Step2 [Step 2: Rule Engine]
        RuleEngine[RuleEngine]
        Rules["7 Rules: Machine Health, Breakdown, Demand Spike, Inventory, Semiconductor, Overload, Workforce"]
        RuleOutput[rule_output: triggered_rules, severity, actions]
    end

    subgraph Step3 [Step 3: ML Models]
        MLManager[MLModelManager]
        BreakdownPred[Breakdown Prediction per line]
        DelayPred[Delay Risk per line]
        SupplierRisk[Supplier Risk Scoring]
        MLOutput[ml_output]
    end

    subgraph Step4 [Step 4: AI Agents]
        AzureOpenAI[Azure OpenAI GPT-5.1]
        Agent1[Line Health Analyst]
        Agent2[Production Planner]
        Agent3[Inventory Controller]
        Agent4[Workforce Coordinator]
        Agent5[Supply Chain Monitor]
        Agent6[Decision Orchestrator]
        CrewResult[crew_result: recommendations, agent_outputs]
    end

    subgraph Step5 [Step 5: Output]
        Recs[Prioritized Recommendations]
        DecisionLog[Decision Log - Audit Trail]
        UI[Streamlit UI]
    end

    Excel1 --> EnhancedLoader
    Excel2 --> EnhancedLoader
    EnhancedLoader --> BuildContext
    BuildContext --> Context
    Context --> RuleEngine
    Context --> MLManager
    RuleEngine --> Rules
    Rules --> RuleOutput
    MLManager --> BreakdownPred
    MLManager --> DelayPred
    MLManager --> SupplierRisk
    BreakdownPred --> MLOutput
    DelayPred --> MLOutput
    SupplierRisk --> MLOutput
    RuleOutput --> Agent1
    MLOutput --> Agent1
    Context --> Agent1
    Agent1 --> Agent2
    Agent2 --> Agent3
    Agent3 --> Agent4
    Agent4 --> Agent5
    Agent5 --> Agent6
    Agent6 --> CrewResult
    Agent1 -.-> AzureOpenAI
    Agent2 -.-> AzureOpenAI
    Agent3 -.-> AzureOpenAI
    Agent4 -.-> AzureOpenAI
    Agent5 -.-> AzureOpenAI
    Agent6 -.-> AzureOpenAI
    CrewResult --> Recs
    CrewResult --> DecisionLog
    Recs --> UI
    DecisionLog --> UI
```

---

## Diagram 2: Simplified Architecture (High-Level)

```mermaid
flowchart LR
    subgraph Input
        Excel[2 Excel Files]
    end

    subgraph Pipeline [AI Decision Engine Pipeline]
        A[Build Context]
        B[Rule Engine]
        C[ML Models]
        D[6 AI Agents]
        E[Decision Log]
    end

    subgraph Output
        Recs[Recommendations]
        UI[Dashboard]
    end

    Excel --> A
    A --> B
    B --> C
    C --> D
    D --> E
    E --> Recs
    Recs --> UI
```

---

# Key Talking Points

Use these for Q&A or to emphasize during the presentation:

1. **Speed:** "Our AI system analyzes disruptions in 60 seconds. Manual planning takes 4 hours. That's 99% faster response time."

2. **Data-Driven:** "We use 100% of our data - 1,000 records from both Excel files, 15 sheets. Nothing is wasted. Every decision is backed by historical patterns."

3. **Multi-Perspective:** "6 specialized AI agents analyze simultaneously - line health, production, inventory, workforce, supply chain, and the orchestrator. Like having 6 expert consultants working in parallel."

4. **Quantified Impact:** "Every recommendation shows exact KPI impact. Not vague suggestions - precise numbers like '+8.5% production efficiency' or '-40% downtime'."

5. **Explainable:** "The AI doesn't just say what to do - it explains why. Every recommendation includes detailed reasoning that managers can verify and trust."

6. **Traceability:** "Full decision log links each recommendation to rules triggered, ML predictions, and KPI impact. Audit-ready for compliance."

7. **Capacity Formulas:** "All impact metrics use strict OEE-based formulas. Effective capacity, spare capacity, units lost - all derived from the same mathematical model."

8. **Single-Line Breakdown:** "We support 5 scenarios: L1, L2, M1, M2, M3. User selects the line; system recalculates everything for that scenario."

---

# How to Export Diagrams for PowerPoint

1. Go to [Mermaid Live Editor](https://mermaid.live)
2. Paste one of the Mermaid code blocks above into the left panel
3. Click **Actions** → **Export as PNG** or **Export as SVG**
4. Insert the exported image into your PowerPoint slide

---

*Document generated for Capstone Project presentation | Neural Newbies | 2026*
