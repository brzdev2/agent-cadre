# agent-cadre

An integrated system for defining, monitoring, and testing multi-agent workflows and runtime environments.

`agent-cadre` provides a comprehensive framework for orchestrating sophisticated, decoupled AI agents within structured runtime environments. It focuses on defining complex multi-agent workflows, monitoring their execution, and rigorous testing of their interactions and runtime settings.

## Features

### Multi-Agent Framework
The system integrates several specialised agents designed to perform specific tasks (research, self-assessment, routing, stream handling), allowing for complex, chained workflow orchestration.

### Dynamic Networking and Provider Integration
Agents can interact with external systems through a robust network layer, supporting integrations with major providers (e.g., Ovhcloud, AWS via boto3, Anthropic). Data stream handling is provided to manage continuous, asynchronous processes.

### Runtime Monitoring and System Inspection
Core modules are implemented to monitor system information and manage environment configurations (preset definitions, routing logic) essential for agent runtime assessment.

### Testing and Validation Suite
A comprehensive testing framework ensures the stability and correctness of the multi-agent workflows. This includes tests for:
*   Working memory functions and data structures.
*   Permissions management configuration.
*   File system interactions and tracing normalization.
*   Command storage and validation.
*   Context engine functionality.
*   External web testing and recovery strategies.

## Project Structure

The repository is structured to separate core agent logic, network providers, utility functions, and extensive testing methodologies.

*   **src/**: Contains the core application logic for all agents, database interactions, system info handling, and network provider implementations.
*   **tests/**: Houses comprehensive unit and integration tests ensuring the fidelity of agent behavior and system stability.
*   **src/network/**: Defines interfaces for interfacing with external AI and cloud services (e.g., `ovhcloud_provider.py`, `anthropic_provider.py`).
*   **src/core/**: Central modules defining the operational components of the agents (e.g., `research_agent.py`, `self_assessment_agent.py`, `langserve_agent.py`).
*   **src/db/**: Utilities for structured data management (e.g., `batch_query.py`, `catalog_snapshot_loader.py`).
*   **src/utils/**: Helper functions for system utilities, file operations, and I/O management.

## Setup Instructions

### Prerequisites
*   Python 3.x

### Installation
Clone the repository:
```bash
git clone https://github.com/brzdev2/agent-cadre.git
cd agent-cadre
```

Since `agent-cadre` is structured around Python runtime environments and testing frameworks, ensure all dependencies are managed.

### Running Tests
The system incorporates a comprehensive testing suite. To ensure all components function correctly, execute the test suites using your environment:
```bash
pytest tests/
```

### Core Execution
Depending on the chosen agent or workflow configuration (e.g., specifying which provider agent to initialize), run the necessary agent script using a tailored setup method:
```bash
python src/build_test_setup.py
```

**Note:** For detailed environment configurations (load settings, credentials), refer to the project documentation and specific integration files within the `src/` directory, such as route definitions (`src/account_routes.py`) and external provider integrations.