# State-Guardian

A framework for monitoring system state, managing persistent configuration, and enforcing immutable version control for distributed agents.

## Description

State-Guardian is a comprehensive system designed to maintain the integrity, configuration, and operational state of distributed systems. It provides a robust framework for system state monitoring, configuration management through YAML-based persistence, and guarantees immutable version control for distributed agents.

The repository implements a collection of tools and modules focused on ensuring system consistency, deploying agents correctly, enforcing policies, calculating divergence (drift), and validating history using methods like Merkel proofs.

## Features

*   **System State Monitoring:** Real-time tracking and monitoring of system metrics and agent states.
*   **Persistent Configuration:** Management of agent configurations and policies using structured YAML files (`agent_config.yaml`, `prompt.yaml`).
*   **Immutable Version Control:** Enforcing strict version control mechanisms to ensure that agent deployments and system states remain immutable and verifiable.
*   **Drift Detection and Action:** Functions to monitor system drift and trigger appropriate actions (`drift_actions.go`).
*   **Configuration Enforcement:** Simulation capabilities to test complex policy rules before application (`policy_simulator.go`).
*   **Distributed Agent Management:** Tools for deploying, updating, and handling communication for distributed agents (`agent_deploy.go`, `networkagentclient.go`).
*   **Data Integrity:** Implementation of techniques such as Merkel proofs for cryptographic verification of system versions and operational history.
*   **Module I/O Handling:** Methods for handling in-memory file systems and data stream processing (`in_memory_fs.go`, `zstd_io.go`).
*   **Testability:** Extensive unit testing coverage to ensure the reliability of monitoring, comparison, sorting, and configuration logic.

## Setup

This project is implemented in Go and primarily revolves around configuration files and source code within the `src` directory.

### Prerequisites

*   Go (1.18+)

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/sherfries129/State-Guardian.git
    cd State-Guardian
    ```

2.  **Build the application:**
    (Note: Full compilation commands may require separate build targets not fully defined here, but typically for Go projects, dependency installation and building command would be initiated from the module root.)
    ```bash
    go build ./...
    ```

### Configuration

The framework relies on external YAML configuration files to define agent setups, monitoring prompts, and build workflows:

*   `agent_config.yaml`: Stores agent-specific configuration.
*   `prompt.yaml`: Defines operational prompts or input strategies.
*   `release.yml`: Manages version releases.
*   `build_workflow.yaml`: Defines the automated workflow and deployment logic.

## Core Modules

The application is built around several core functional areas covering agent interaction, state persistence, verification, and monitoring:

*   **Monitoring and System Management:** Functions responsible for tracking system status, calculating configuration drift, and reporting cluster overviews.
*   **Agent Lifecycle:** Logic for deployment, activation, signaling, and monitoring distributed agents.
*   **Data Integrity and Testing:** Components dedicated to version checking, diff calculation, verifying build information, and enforcing immutable state requirements using statistical and cryptographic techniques.
*   **State Persistence:** Modules handling configuration storage (e.g., in-memory FS) and data synchronization.
*   **Networking and Communication:** Handlers for client interactions, stream management, and distributed communication protocols.