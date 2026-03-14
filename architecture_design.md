# College Campus Assistant: AI Architecture Design

## 1. System Architecture Diagram

The multi-layer architecture below isolates user interaction, AI processing capabilities, back-end transactional systems, and data storage to ensure a scalable and secure campus assistant.

```mermaid
graph TD
    classDef default fill:#f9f9f9,stroke:#333,stroke-width:1px,color:#000000;
    classDef UserLayer fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#000000;
    classDef AILayer fill:#fff3e0,stroke:#e65100,stroke-width:2px,color:#000000;
    classDef SysLayer fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#000000;
    classDef DataLayer fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px,color:#000000;

    %% User Layer
    subgraph User Layer
        UI(User Interface: Web/Mobile App):::UserLayer
    end

    %% AI Agent Layer
    subgraph AI Agent Layer
        Controller{AI Agent Controller}:::AILayer
        InputNLP[Input Processing / NLP module]:::AILayer
        IntentDet[Intent Detection module]:::AILayer
        Decision[Decision / Reasoning Engine]:::AILayer
        ResponseGen[Response Generation module]:::AILayer
    end

    %% Campus Systems Layer
    subgraph Campus Systems Layer
        EventAPI[Event Information Service]:::SysLayer
        FacilityAPI[Facility Information Service]:::SysLayer
        AvailEngine[Availability Checking Engine]:::SysLayer
        ConstraintMod[Constraint Validation Module]:::SysLayer
        ConfirmMgr[Confirmation Manager]:::SysLayer
        BookingSys[Booking / Registration System]:::SysLayer
    end

    %% Data Layer
    subgraph Data Layer
        VectorDB[(Vector Database: Pinecone/FAISS)]:::DataLayer
        CampusDB[(Campus Databases: PostgreSQL/MongoDB)]:::DataLayer
    end

    %% Flows
    UI <-->|User Request / Response| Controller
    
    Controller -->|Raw Text| InputNLP
    InputNLP --> IntentDet
    IntentDet --> Decision
    Decision <-->|Coordinates action| Controller
    Controller -->|Synthesize| ResponseGen
    
    Decision <-->|Fetch events| EventAPI
    Decision <-->|Fetch facilities| FacilityAPI
    Decision <-->|Check availability| AvailEngine
    Decision <-->|Validate rules| ConstraintMod
    Decision <-->|Request consent| ConfirmMgr
    
    ConfirmMgr <-->|Perform transaction| BookingSys
    
    EventAPI -.- VectorDB
    EventAPI -.- CampusDB
    FacilityAPI -.- CampusDB
    AvailEngine -.- CampusDB
    ConstraintMod -.- CampusDB
    BookingSys -.- CampusDB
```

## 2. Agent Decision & Execution Flow

The flow diagram below demonstrates the detailed step-by-step reasoning cycle of the AI agent, specifically emphasizing intent routing, validations, edge-cases, and human-in-the-loop confirmation before sensitive actions (like booking) are committed.

```mermaid
flowchart TD
    %% Node Styling
    classDef default fill:#f9f9f9,stroke:#333,stroke-width:1px,color:#000000;
    Start((Start)) --> UI[Receive User Input]
    UI --> NLP[Process Input via NLP Module]
    NLP --> Intent{Intent Detection}

    %% Intent Routing
    Intent -->|Events| EventSys[Query Event Information Service]
    Intent -->|Facilities| FacSys[Query Facility Information Service]
    Intent -->|Booking / Registration| AvailCheck{Is Room/Lab Available?}

    %% Informational Flows
    EventSys --> Combine[Combine Intermediate Results]
    FacSys --> Combine

    %% Transactional Flow (Bookings)
    AvailCheck -->|No| RejectAvail[Generate 'Not Available' Response]
    AvailCheck -->|Yes| ConstraintCheck{Check Operational Constraints}

    ConstraintCheck -->|Violated| RejectConstraint[Generate 'Constraint Violated' Response]
    ConstraintCheck -->|Satisfied| ConfirmMgr{Ask User For Confirmation}

    ConfirmMgr -->|User Denies| CancelBooking[Generate 'Booking Canceled' Response]
    ConfirmMgr -->|User Confirms| ExecuteBooking[Submit to Booking System]

    ExecuteBooking --> Combine
    
    %% Finalization
    Combine --> ResponseGen[Generate Final Response]
    ResponseGen --> End((End))
    
    RejectAvail --> End
    RejectConstraint --> End
    CancelBooking --> End
```

## 3. System Explanation

The AI agent acts as the highly capable, autonomous orchestrator of the college campus assistant system. When a user submits a query through the UI, the **AI Agent Controller** immediately routes the input to the **Input Processing / NLP module** to extract entities and context, followed by the **Intent Detection module** to classify whether the user is checking events, looking for facility information, or trying to make a booking. This structured payload is then passed to the core **Decision / Reasoning Engine** (powered by a Large Language Model). For simple informational queries, the Decision Engine concurrently delegates retrieval tasks to the **Event Information Service** and **Facility Information Service**, and subsequently combines these intermediate results to serve a synthesized response.

For transactional requests (e.g., booking a lab), the agent employs a robust verification workflow. It first communicates with the **Availability Checking Engine** to ensure the desired room/lab is free. If available, the agent calls the **Constraint Validation Module** to verify institutional operational rules (such as *"Students cannot book a lab after 10 PM"*). Assuming all validations pass, the engine leverages the **Confirmation Manager** to pause the automated execution flow and prompt the user for explicit intent confirmation. Once the user approves, the agent successfully executes the transaction via the **Booking System** and leverages the **Response Generation module** to deliver a conclusive, clear result back to the user.

## 4. Technologies, Libraries, and Frameworks

*   **Agent Orchestration:** **LangGraph** or **LangChain**. These frameworks are ideal for building structured, stateful, and cyclical AI workflows where different functional components (availability checking, constraint validation) can be defined as interconnected "nodes" or "tools" available to the agent.
*   **Core Reasoning & NLP:** **OpenAI GPT-4o** or **LLaMA 3**. These Large Language Models serve as the brains for the *Decision / Reasoning Engine*, offering superior natural language understanding, entity extraction, and function-calling capabilities needed to strictly decide which internal service to query.
*   **Backend API / Services:** **Python FastAPI** or **Node.js (NestJS)**. Python is highly compatible with the AI/ML ecosystem (LangChain/LlamaIndex), while FastAPI provides exceptional performance and asynchronous capabilities required for parallel calls to microservices across the campus.
*   **Databases (Transactional & Knowledge Validation):** **PostgreSQL** or **MongoDB**. Relational or NoSQL databases are robust choices to maintain the state of the *Booking System*, log facility schedules, and hold operational constraint records.
*   **Knowledge Retrieval (RAG):** **Pinecone**, **FAISS**, or **Milvus** (Vector Databases). Since campus events and unstructured data (like facility handbooks or rule policies) change frequently, a vector database enables the implementation of Retrieval-Augmented Generation (RAG). The agent can securely fetch up-to-date conversational knowledge based on semantic search queries instead of solely relying on rigid SQL schemas.
