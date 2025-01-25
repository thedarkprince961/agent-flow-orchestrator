# agent-flow-orchestrator

Manages agent workflows, session states, data parsing, and realtime system metrics for automated operations.

The `agent-flow-orchestrator` is a comprehensive framework designed to manage the lifecycle of complex, automated operations by coordinating agent workflows, tracking session states, parsing external data, and providing real-time visibility into system metrics. It serves as the central brain for automating complex processes, ensuring state coherence across distributed operations, and providing deep analytical insights.

## ✨ Features

*   **Agent Workflow Management:** Orchestrates complex agent workflows, tracking steps, synchronizing team data, and managing agent session states.
*   **Data & Artifact Parsing:** Includes utilities for parsing external data, handling structured fields, extracting artifact details, and schema generation.
*   **Realtime Monitoring & Analytics:** Integrates system metrics and provides a mechanism (like `datadog_dashboard.tf`) for visualizing real-time system health during operation.
*   **Session & State Tracking:** Manages detailed agent session histories and layout specifications.
*   **System & UI Interaction:** Includes components for interacting with the environment, such as detecting profiles, interacting with the terminal, and processing screen transitions.
*   **Database Persistence:** Manages the persistence of results and structured data related to agent activities.

## ⚙️ Architecture Overview

The orchestrator is built upon a decoupled architecture focusing on core agent logic, utility functions, data interfaces, and infrastructure provisioning.

The system consists of a core logic layer that manages agent sessions and flow control, supported by specialized utilities for scheduling, data manipulation, and interaction with external systems. Infrastructure (leveraging Terraform) ensures the necessary execution environment is provisioned.

## 🚀 Setup and Installation

This project requires Node.js/TypeScript based tooling and Terraform for infrastructure definitions.

### Prerequisites

*   Node.js (for TypeScript/JavaScript functionality)
*   npm or yarn
*   Terraform (for infrastructure provisioning)

### Installation Steps

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/thedarkprince961/agent-flow-orchestrator.git
    cd agent-flow-orchestrator
    ```

2.  **Install dependencies:**
    *   Ensure a proper Node.js environment is configured.
    *   Install development dependencies:
        ```bash
        npm install
        ```

3.  **Infrastructure Setup (Optional):**
    Use Terraform to define and provision the necessary infrastructure:
    ```bash
    # Initialize Terraform
    terraform init
    # Plan the changes
    terraform plan
    # Apply the configuration (Requires correct provider setup)
    terraform apply
    ```

4.  **Running the Application/Process:**
    Specific execution steps detailed in environment setup documentation may follow once the operational requirements are defined.

## 📁 Project Structure Highlights

The repository is organized into functional domains, including:

*   `src/core/`: Contains the primary agent logic, session state management, and core agent entities (e.g., `codex_agent.ts`, `agent_sessions_*`).
*   `src/utils/`: Houses modular utility functions, including data parsing (`artifact_utils.ts`, `schedule_parser.ts`), UI/UX helpers, and system metric retrieval (`system_metrics.ts`).
*   `src/db/`: Manages data transformation and results persistence (`dts_transformer.ts`, `results_persistence.ts`, `schema_generator.ts`).
*   `src/tests/`: Contains testing suites for core functionality and service routes (e.g., `artifact_owner_test.ts`, `feedback_route_test.ts`).
*   `infrastructure.tf`/`main.tf`: Defines the underlying cloud and system infrastructure.