# Honeycomb 🍯

**A modular and intelligent personal assistant ecosystem.**

Honeycomb is a long-term project designed to be a comprehensive personal assistant. It is composed of independent modules that work together to help you with various aspects of your life, starting with personal finance, powered by an AI core.

## 🧩 Current Modules

| Module | Name | Description | Status |
| :--- | :--- | :--- | :--- |
| **`fibi`** | Finance Brain | Core application for budgeting, transaction tracking, and financial planning. Provides APIs for AI modules to interact with financial data. | `🟢 Active Development` |
| **`ai-core`** | (Pending Name) | The AI gateway. Will host multiple models for natural language processing (NLP), voice recognition, and data analysis to provide insights and interact with other modules. | `🟡 Planning` |

## 🚀 Getting Started

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes.

### Prerequisites

*   Java 17 or higher (for `fibi`)
*   Python 3.10+ (for `ai-core`)
*   Docker 
## 📡 Architecture & Communication

Honeycomb modules are designed to be loosely coupled and communicate over well-defined APIs.

*   **`fibi`** exposes two primary interfaces:
    *   **REST API (`/api/**`)**: Used for standard CRUD operations, best for web clients or general-purpose queries.
    *   **gRPC Service**: Used for high-performance, low-latency communication with the `ai-core` module, especially for internal service-to-service data streaming and heavy analysis tasks.

*   **`ai-core`** will consume these APIs to retrieve data, perform analysis, and provide feedback and predictions.

## 🤝 Contributing

(Instructions for contributing will go here in the future. This is a personal project for now).

## 📜 License

This project is currently private.