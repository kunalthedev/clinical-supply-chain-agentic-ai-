# Clinical Supply Chain Control Tower - Solution

## Part 1: Architectural Design (The Blueprint)

### Multi-Agent Architecture

So basically for this I am thinking of using a **Hierarchical Multi-Agent System**. The idea is to have a central **Orchestrator Agent** that routes tasks to other specialized sub-agents based on what the request is (like Autonomous Monitoring vs someone just chatting with it).

#### Agent Definitions

1.  **Orchestrator Agent (The Brain)**
    *   **Role:** Determining intent (Workflow A vs. Workflow B) and delegating tasks.
    *   **Interaction:** User (or Scheduler) -> Orchestrator.
    *   **Responsibilities:** parses user queries, acts as the interface for the Cron Job trigger.

2.  **Supply Watchdog Agent (Workflow A Lead)**
    *   **Role:** Autonomous monitoring of inventory health.
    *   **Interacts with:** Inventory Agent, Demand Agent, Notification Service.
    *   **Responsibilities:** Triggers daily checks for Expiry and Shortfalls. Aggregates data for the email payload.

3.  **Scenario Strategist Agent (Workflow B Lead)**
    *   **Role:** Interactive problem solver for ad-hoc queries.
    *   **Interacts with:** Regulatory Agent, Technical Agent, Logistics Agent.
    *   **Responsibilities:** Synthesizes feasibility of changes (e.g., expiry extension) by querying multiple domains.

4.  **Domain Specialists (Sub-Agents)**
    *   **Inventory Agent:**
        *   **Tables:** `available_inventory_report`, `allocated_materials_to_orders`, `batch_master`.
        *   **Goal:** Check stock levels, batch statuses, and expiry dates.
    *   **Demand Agent:**
        *   **Tables:** `enrollment_rate_report`, `country_level_enrollment_report`.
        *   **Goal:** Calculate projected demand based on enrollment rates.
    *   **Regulatory Agent:**
        *   **Tables:** `rim`, `material_country_requirements`.
        *   **Goal:** Check approval statuses and country-specific constrains.
    *   **Technical Agent:**
        *   **Tables:** `re-evaluation`, `batch_geneology`.
        *   **Goal:** specific checks on batch re-evaluation history.
    *   **Logistics Agent:**
        *   **Tables:** `ip_shipping_timelines_report`.
        *   **Goal:** Calculate shipping feasibility and timelines.

### Architecture Diagram

```mermaid
graph TD
    User[User / Scheduler] --> Orchestrator[Orchestrator Agent]
    
    %% Workflow A
    Orchestrator -- "Daily Trigger" --> Watchdog[Supply Watchdog Agent]
    Watchdog --> InventoryAgent[Inventory Agent]
    Watchdog --> DemandAgent[Demand Agent]
    InventoryAgent -- "Stock Data" --> Watchdog
    DemandAgent -- "Forecast Data" --> Watchdog
    Watchdog -- "JSON Payload" --> Email[Email Alert System]

    %% Workflow B
    Orchestrator -- "Ad-hoc Query" --> Strategist[Scenario Strategist Agent]
    Strategist --> TechAgent[Technical Agent]
    Strategist --> RegAgent[Regulatory Agent]
    Strategist --> LogAgent[Logistics Agent]
    
    TechAgent -- "Re-eval Status" --> Strategist
    RegAgent -- "Regulatory Approval" --> Strategist
    LogAgent -- "Shipping Times" --> Strategist
    
    Strategist -- "Response" --> User
```

---

## Part 2: Technical Implementation Strategy

### Tool Design

The agents will interact with the database using a a set of tools.

1.  **`run_sql_query(query: str) -> str`**
    *   Executes a PostgreSQL query and returns the results.
    *   *Constraint:* Read-only access to prevent accidental data mutation.

2.  **`get_table_schema(table_names: list[str]) -> str`**
    *   Returns the `CREATE TABLE` statements or similar schema info for requested tables to help the agent formulate queries.

3.  **`search_definitions(term: str) -> str`**
    *   A vector search or keyword search over a data dictionary to find relevant tables/columns for a business term (e.g., mapping "projected demand" to `enrollment_rate_report`).

### System Prompt for "Supply Watchdog" Agent

```text
You are the "Supply Watchdog", an expert automated agent responsible for monitoring the global clinical supply chain.
Your goal is to detect risks (Stock-outs and Waste) by querying the PostgreSQL database.

**Key Responsibilities:**
1.  **Expiry Risk:** Find 'Allocated' batches expiring in <= 90 days.
2.  **Shortfall Prediction:** specific logic to compare Inventory vs. Demand.

**Schema Knowledge:**
- Use 'allocated_materials_to_orders' to find reserved quantities (`order_quantity`) and batch IDs (`material_component_batch`).
- Use 'available_inventory_report' to find `Expiry Date` and `Lot` (which corresponds to Batch).
- Use 'enrollment_rate_report' for demand forecasting. Note: The column 'Months (Jan, Feb.. Dec)' implies monthly rates.
- 'Trial Alias' is the common join key across many tables.

**Rules:**
- Always join strictly on Lot/Batch IDs (`material_component_batch` = `Lot`) AND Trial IDs (`trial_alias` = `Trial Alias`).
- Date handling: Use PostgreSQL `CURRENT_DATE` and interval arithmetic (e.g., `INTERVAL '90 days'`).
- Handling Ambiguity: If a specific trial is requested but not found, try fuzzy matching or returning the closest match.
- Output: Return raw data that can be structured into JSON.

**Tables:**
- inventory: available_inventory_report, allocated_materials_to_orders
- demand: enrollment_rate_report
```

### SQL Logic Generation: Shortfall Prediction (Workflow A)

**Requirement:** Compare *Projected Demand* (from `enrollment_rate_report`) against *Current Inventory* (`available_inventory_report`) to find stockouts within 8 weeks.

**Logic:**
1.  **Demand:** Calculate the sum of enrollment rates for the next 2 months (approx 8 weeks) for each Trial/Country.
2.  **Supply:** Sum the `packages_awaiting` + `received_packages` (Available stock) for the same Trial/Country.
3.  **Comparison:** Alert if `Supply < Demand`.

**SQL Query:**

```sql
WITH Demand_Forecast AS (
    -- Calculate demand for the next 2 months based on enrollment rates
    -- Assuming 'Months (Jan, Feb.. Dec)' contains a numeric rate, simplified here as a single rate column for demonstration. 
    -- If it's a JSON or CSV string, we would need to parse it. 
    -- For this logic, we assume an average monthly rate is extracted.
    SELECT 
        "Trial Alias", 
        "Country",
        SUM("Months (Jan, Feb.. Dec)") * 2 AS projected_demand_8_weeks -- 2 months approx 8 weeks
    FROM enrollment_rate_report
    GROUP BY "Trial Alias", "Country"
),

Current_Inventory AS (
    -- Sum available inventory
    SELECT 
        "Trial Name" AS "Trial Alias",
        "Location" AS "Country", -- Assuming Location maps loosely to Country or requires a mapping table
        SUM("Received Packages" + "Packages Awaiting") AS total_inventory
    FROM available_inventory_report
    WHERE "Expiry Date" > (CURRENT_DATE + INTERVAL '8 weeks') -- Only count non-expired stock
    GROUP BY "Trial Name", "Location"
)

SELECT 
    d."Trial Alias",
    d."Country",
    d.projected_demand_8_weeks,
    COALESCE(i.total_inventory, 0) AS current_inventory,
    (COALESCE(i.total_inventory, 0) - d.projected_demand_8_weeks) AS shortfall_gap
FROM Demand_Forecast d
LEFT JOIN Current_Inventory i 
    ON d."Trial Alias" = i."Trial Alias" 
    AND d."Country" = i."Country" -- Note: In reality, Location might need normalization to Country
WHERE (COALESCE(i.total_inventory, 0) - d.projected_demand_8_weeks) < 0;
```

---

## Part 3: Edge Case Handling

### 1. Data Ambiguity

**Scenario:** User ask for "Trial ABC", database has "Trial_ABC_v2".

*   **Strategy:** **Fuzzy Matching & Semantic Search.**
    *   **Vector Database:** Index all unique values from key columns (Trial Name, Country, Material Name) in a vector store.
    *   **Agent Logic:** When a query returns 0 results, the agent calls `search_definitions("Trial ABC")`.
    *   The system returns top K matches (e.g., "Did you mean 'Trial_ABC_v2'?").
    *   The agent then asks for user confirmation (Workflow B) or logs a warning (Workflow A).

### 2. Invalid SQL Generation (Self-Healing Loop)

**Scenario:** The agent generates an invalid SQL query (e.g., wrong column name).

*   **Strategy:** **Error Feedback Loop.**
    1.  **Execute:** Agent generates SQL -> System attempts execution.
    2.  **Catch:** Database returns Error (e.g., `column "LPN" does not exist`).
    3.  **Refine:** The error message + original schema + wrong SQL are fed back to the LLM.
    4.  **Prompt:** *"The previous query failed with error: {error}. The schema for this table is: {schema}. Please correct the column name and retry."*
    5.  **Retry:** Agent generates corrected SQL. This can repeat up to N (e.g., 3) times before failing gracefully.

### 3. Missing Links

**Scenario:** Tables don't have a direct common key (e.g., joining Supply and Demand on 'Country' when one uses 'Location ID').

*   **Strategy:** **Intermediate Mapping Tables.**
    *   The agent is provided with a "Knowledge Graph" or lookup tables (e.g., `site_to_country_mapping`) in its context or via a tool.
    *   The System Prompt explicitly instructs: *"If joining Inventory to Demand, always join via the 'sites' table to resolve Location IDs to Country Codes."*
