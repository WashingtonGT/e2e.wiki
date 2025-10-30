
##  1. Scope Definition

The scope section defines what the system is and isn’t, who it serves, and what boundaries or constraints govern it.
Think of it as the contract between stakeholders and the development team — setting the context for all requirement items.

### 1.1 Purpose

Describe:

* The system/product name
* Its primary mission or goal
* Intended audience and user groups
* Relationship to other systems or business processes

### 1.2 System Context

Define:
* System boundary (what’s inside vs. external)
* Interfaces (to other systems, services, or users)
* Actors & stakeholders (roles interacting with the system)

### 1.3 Scope of Functionality

List major functional domains or capabilities the system covers.

### 1.4 Scope of Performance / Quality Goals

Summarize quantitative system targets (non-functional dimensions).

Category     | Goal
--           | --
Performance  | Response time ≤ 2s for 95% of requests
Availability | ≥ 99.9% uptime
Scalability  | How many users (concurrent users) to serve
Security     | Compliance with ISO 27001 & data encryption in transit and at rest
Usability    | 80% of users can complete core tasks within 5 minutes of onboarding

### 1.5 Scope Exclusions

Explicitly state what is out of scope (to prevent misunderstandings).

## 2. Requirement Item Types
Your SRS should organize all requirements into distinct, traceable categories.
Each item should have a unique tag and be measurable or testable.

### 2.1 Functional Requirements (FR)

Describe what the system shall do. Captures functions, interactions, and behaviors.

**Functional Requirement Hierarchy**
 
Level | Description | Trace to | Example
--    | --                            | -- | --
L1    | Mission Goal                  | Product Vision | “Digitalize law enforcement workflows”
L2    | Function Group / Capability   | Vision Goal    | “Case Management”
L3    | Feature / Sub-Function        | Capability     | “Create Case”
L4    | Functional Requirement        | Feature        | “System shall generate a unique Case ID”
L5    | User Story                    | Implementation Spec | “Implement Case ID generator”

#### 2.1.1 Function Group / Capability
A Function Group (or Capability) is a logical cluster of related functions that collectively deliver a distinct business outcome or system service.
It sits between high-level business objectives and individual functional requirements, serving as the bridge between “why” and “what.”

You can think of it as a module of system purpose, not yet implementation detail.

