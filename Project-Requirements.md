## Glossary

**Admin**: The authorized operator who manages workflows, system settings, and platform operations.

**Assignment**: A job allocation returned by the scheduler to a browser worker for execution.

**Browser Worker**: A browser client that receives tasks, executes them, and submits results.

**Identity**: The worker-linked authentication identity used to access protected worker operations.

**Job**: A runtime execution unit created from a workflow definition.

**Payment Event**: A persistent record representing a payment-related action for a completed job.

**Scheduler**: The central backend service that manages workers, assignments, workflows, results, and payments.

**System Metadata**: Persistent key-value configuration data used by the scheduler.

**Workflow**: A structured task definition composed of nodes and dependencies.

**Workflow Node**: A single executable step within a workflow.

## 1. Functional Requirements

### 1.1 Access and Role Requirements

#### 1.1.1 System Role Requirements

##### 1.1.1.1 There shall be 2 primary roles in the platform:

Admin: Authorized operator of the scheduler

Browser Worker: Browser-based executor of WebAssembly jobs

##### 1.1.1.2 Admin requests shall require bearer token authorization.

##### 1.1.1.3 Browser workers shall be authenticated before accessing protected worker operations when authentication is enabled (authentication is performed through wallet-based verification using browser wallet extensions such as MetaMask or Coinbase Wallet, rather than a traditional login/register system).

### 1.2 Worker Requirements

##### 1.2.1 The system shall allow a worker to access the worker interface.

##### 1.2.2 The system shall allow a worker to start task execution.

##### 1.2.3 The system shall allow a worker to stop task execution.

##### 1.2.4 The system shall display the current worker status.

##### 1.2.5 The system shall display the current task or assignment information.

##### 1.2.6 The system shall allow a worker to connect an identity when authentication is enabled.

##### 1.2.7 The system shall allow a worker to view execution logs.

##### 1.2.8 The system shall allow a worker to view payment history.

##### 1.2.9 The system should allow a worker to view runtime information exposed by the platform (optional).

### 1.3 Workflow Requirements

##### 1.3.1 The system shall load workflows from JSON workflow specifications.

##### 1.3.2 The system shall reject invalid workflow definitions and provide feedback to the admin.

##### 1.3.3 A workflow shall be represented as a directed acyclic graph of nodes.

##### 1.3.4 Workflow nodes may define dependencies on other nodes.

##### 1.3.5 The system shall support configurable scheduling or ordering strategies.

##### 1.3.6 The system shall enqueue only nodes whose dependencies are satisfied.

##### 1.3.7 The system shall unlock dependent nodes after prerequisite node finalization.

##### 1.3.8 The system shall persist finalized workflow node outputs.

### 1.4 Consensus and Payment Requirements

##### 1.4.1 The system shall support replicated execution of a job according to the configured replication factor.

##### 1.4.2 The system shall validate job results according to the configured result acceptance strategy.

##### 1.4.3 The system shall reject invalid result payloads that do not match the declared result schema.

##### 1.4.4 The system shall create payment records for successful job completions according to platform rules.

##### 1.4.5 The system shall persist payment events.

### 1.5 Administrative Requirements

##### 1.5.1 The system shall allow admins to list available workflows.

##### 1.5.2 The system shall allow admins to upload workflow JSON files.

##### 1.5.3 The system shall allow admins to upload related workflow implementation files.

##### 1.5.4 The system shall allow admins to activate a workflow.

##### 1.5.5 The system shall allow admins to configure workflow execution behavior during activation.

##### 1.5.6 The system shall expose runtime statistics and workflow/job snapshots.

## 2. Non-Functional Requirements

##### 2.1 The platform shall be accessible through modern web browsers.

##### 2.2 The system shall support concurrent task execution by multiple browser workers.

##### 2.3 The system shall provide responsive worker and admin operations during normal use.

##### 2.4 The system shall continue workflow progression and result processing without unnecessarily blocking active workers.

##### 2.5 The system should be able to scale to support an increasing number of workers, jobs, and workflows.

##### 2.6 The system shall protect administrative operations from unauthorized access.

##### 2.7 The system shall protect worker privacy.

##### 2.8 The system shall protect sensitive operational actions such as payment handling.

##### 2.9 The system shall provide runtime visibility for workflows, jobs, and worker activity.

##### 2.10 The system shall preserve workflow state, payment state, and system metadata in persistent storage.

##### 2.11 The system shall support integration with required external services.



