# LFX Project Proposal: Workflow APIs for Zowe Client Java SDK

## Project Overview

**Project Name:** Workflow APIs for Zowe Client Java SDK  
**Duration:** 3-4 Months (Full-time engagement)  
**Compensation:** Unpaid (Open source contribution)  
**Organization:** Zowe Project (Open Mainframe Project - Linux Foundation)

### Executive Summary

This project enhances the Zowe Java SDK by implementing comprehensive support for the z/OSMF Workflow REST APIs. The Zowe Java SDK is a modern, open-source toolkit that enables Java developers to interact with z/OS systems programmatically. By adding Workflow API support, we will empower the Java community to build robust automation and tooling for z/OS using modern Java frameworks, libraries, and delivery pipelines.

### Key Objectives

1. **Implement 11 core Workflow REST API operations** from the z/OSMF specification
2. **Build type-safe Java wrappers** for complex REST workflows with full request/response handling
3. **Provide comprehensive error handling and logging** aligned with z/OSMF error response standards
4. **Create thorough test coverage** including unit, integration, and acceptance tests
5. **Deliver complete documentation** with examples and best practices
6. **Enable broader z/OSMF API coverage** in the Zowe SDK ecosystem

---

## Project Scope & API Deliverables

### Core Workflow Operations (11 APIs)

| API Operation | HTTP Method | Endpoint | Priority | Complexity |
|---|---|---|---|---|
| Create Workflow | POST | `/zosmf/workflow/rest/1.0/workflows` | P0 | High |
| Get Workflow Properties | GET | `/zosmf/workflow/rest/1.0/workflows/<workflowKey>` | P0 | High |
| List Workflows | GET | `/zosmf/workflow/rest/1.0/workflows` | P0 | Medium |
| Start Workflow | PUT | `/zosmf/workflow/rest/1.0/workflows/<workflowKey>/operations/start` | P1 | High |
| Cancel Workflow | PUT | `/zosmf/workflow/rest/1.0/workflows/<workflowKey>/operations/cancel` | P1 | Medium |
| Delete Workflow | DELETE | `/zosmf/workflow/rest/1.0/workflows/<workflowKey>` | P1 | Low |
| Retrieve Workflow Definition | GET | `/zosmf/workflow/rest/1.0/workflowDefinition` | P2 | Medium |
| Archive Workflow | POST | `/zosmf/workflow/rest/1.0/workflows/<workflowKey>/operations/archive` | P2 | Medium |
| List Archived Workflows | GET | `/zosmf/workflow/rest/1.0/archivedworkflows` | P2 | Low |
| Get Archived Workflow Properties | GET | `/zosmf/workflow/rest/1.0/archivedworkflows/<workflowKey>` | P2 | Low |
| Delete Archived Workflow | DELETE | `/zosmf/workflow/rest/1.0/archivedworkflows/<workflowKey>` | P2 | Low |

---

## 3-4 Month Timeline & Approach

### Phase 1: Foundation & Design (Weeks 1-3)

**Goals:**
- Analyze existing Zowe Java SDK architecture
- Design Java abstraction layer for Workflow APIs
- Set up development environment and infrastructure

**Deliverables:**
1. **Architecture Document** (ADR - Architecture Decision Record)
   - Design pattern for API client abstraction
   - Error handling strategy aligned with z/OSMF spec
   - Response model structure and serialization approach
   - Logging and instrumentation strategy

2. **API Design Document**
   - Java class hierarchy for workflow operations
   - Method signatures for all 11 API operations
   - Builder patterns for complex request objects (e.g., Create Workflow)
   - Configuration requirements (authentication, base URL)

3. **Setup & Configuration**
   - Clone and analyze Zowe Java SDK repository structure
   - Set up Maven module for `zowe-java-sdk-workflows`
   - Configure CI/CD pipeline integration
   - Create test infrastructure and mock z/OSMF server setup

**Key Activities:**
- Code review of existing Zowe SDK modules (e.g., TSO/E, USS, Jobs APIs)
- Team synchronization with project maintainers
- Design review sessions

**Effort:** ~50 hours

---

### Phase 2: Core API Implementation - Batch 1 (Weeks 4-6)

**Goals:**
- Implement Priority 0 (P0) workflow operations
- Build foundational infrastructure (error handling, models)

**Deliverables:**

#### Issue 1: Implement Core Data Models & Error Handling
- **WorkflowInfo** model (with all required fields from spec)
- **WorkflowRequest** builder for create operations
- **WorkflowResponse** wrapper with status handling
- **WorkflowException** and error mapping hierarchy
- HTTP status code handling (200, 201, 202, 204, 4xx, 5xx)

#### Issue 2: Implement `CreateWorkflow` Operation
- Accept workflow definition file (data set or UNIX path)
- Handle variable input files and variable arrays
- Support workflow access types (Public, Restricted, Private)
- Support remote system authentication
- Parse and return workflow key from response

**Request Parameters:**
- workflowName, workflowDefinitionFile, system, owner (required)
- variableInputFile, variables, accessType, assignToOwner (optional)
- JCL-specific parameters (accountInfo, jobStatement, deleteCompletedJobs)

**Response:**
- HTTP 201: Created with workflow key, description, ID, version, vendor

#### Issue 3: Implement `GetWorkflowProperties` Operation
- Retrieve full workflow properties by workflowKey
- Support optional query parameters: `returnData=steps,variables`
- Parse complex nested structures:
  - steps[] with conditional/calling/template/REST step variations
  - variables[] with scope and type information
  - automationStatus details
  - jobInfo and jobfiles arrays

#### Issue 4: Implement `ListWorkflows` Operation
- Filter by workflowName (regex support), category, system, statusName, owner, vendor
- Return array of workflow-info objects
- Support pagination considerations (200 workflow limit)

**Testing (all issues):**
- Unit tests for all model classes
- Mock HTTP responses for each operation
- Error code validation (400, 401, 403, 404, etc.)
- Integration tests with mock z/OSMF server

**Effort:** ~80 hours

---

### Phase 3: Core API Implementation - Batch 2 (Weeks 7-9)

**Goals:**
- Implement Priority 1 (P1) workflow operations
- Build automation and workflow control capabilities

**Deliverables:**

#### Issue 5: Implement `StartWorkflow` Operation
- Support automation readiness conditions
- Handle parallel-steps workflows (containsParallelSteps=true)
- Optional parameters:
  - resolveConflictByUsing (outputFileValue, existingValue, leaveConflict)
  - stepName (automation start point)
  - performSubsequent (process subsequent automated steps)
  - notificationUrl (optional webhook for completion)

**Response:**
- HTTP 202: Accepted (async operation)
- Parse notification JSON structure

#### Issue 6: Implement `CancelWorkflow` Operation
- Validate workflow ownership
- Handle "Automation in Progress" conflicts
- Return updated workflow name with cancel timestamp

**Error Handling:**
- 403: Forbidden (not workflow owner)
- 404: Not found (invalid workflowKey)
- 409: Conflict (automation in progress)

#### Issue 7: Implement `DeleteWorkflow` Operation
- Enforce authorization (owner or admin)
- Prevent deletion while in automation
- Handle called workflow dependencies

**Response:**
- HTTP 204: No content on success

#### Issue 8: Implement `RetrieveWorkflowDefinition` Operation
- Accept definitionFilePath (required)
- Support workflowDefinitionFileSystem (optional, remote system)
- Handle returnData query params (steps, variables)
- Parse complex step and variable definitions
- Support field-level metadata (validation, defaults, constraints)

**Effort:** ~75 hours

---

### Phase 4: Advanced Features & Archived Workflows (Weeks 10-12)

**Goals:**
- Implement archiving operations (P2)
- Complete workflow lifecycle management
- Performance optimization

**Deliverables:**

#### Issue 9: Implement `ArchiveWorkflow` Operation
- Validate workflow state (in-progress, complete, canceled)
- Check for automation/lock conflicts
- Return archived workflow key

**Response:**
- HTTP 201: Created with workflow key

#### Issue 10: Implement `ListArchivedWorkflows` Operation
- Support orderBy query parameter (desc/asc by time)
- Support view parameter (user/domain for provisioning workflows)
- Return archivedInstanceURI for each archived workflow
- Default: user view with up to 200 instances

#### Issue 11: Implement `GetArchivedWorkflowProperties` Operation
- Retrieve archived workflow full properties
- Support returnData query params (steps, variables)
- Include archivedTime field
- Handle authorization (owner/domain owner)

#### Issue 12: Implement `DeleteArchivedWorkflow` Operation
- Permanently remove archived workflow
- Enforce authorization rules
- Return HTTP 204 on success

**Effort:** ~60 hours

---

### Phase 5: Testing, Documentation & Polish (Weeks 13-15)

**Goals:**
- Achieve >85% code coverage
- Create comprehensive documentation
- Integration testing with real z/OSMF system (if available)

**Deliverables:**

#### Issue 13: Comprehensive Test Suite
- **Unit Tests:** All model classes, builders, error handlers
- **Integration Tests:** Mock z/OSMF server with full request/response cycles
- **Acceptance Tests:** End-to-end workflow scenarios
- **Error Path Testing:** All HTTP error codes, edge cases
- **Performance Tests:** Large response handling, concurrent operations

**Coverage Targets:**
- Models & builders: 95%+
- API operations: 90%+
- Error handling: 85%+
- Overall: >85%

#### Issue 14: API Documentation
- **JavaDoc** for all public classes and methods
- **README.md** with quick-start guide
- **Examples directory** with 5-7 sample scenarios:
  1. Create and start a simple workflow
  2. List and filter workflows
  3. Handle workflow automation
  4. Archive and retrieve archived workflows
  5. Error handling and retry logic
  6. Using complex variable arrays
  7. Parallel workflow execution

#### Issue 15: Integration with Zowe Ecosystem
- Add Maven dependency documentation
- Update Zowe Java SDK README
- Create contribution guide for maintainers
- Add GitHub Actions CI/CD validation
- Integration with Zowe CLI Java plugin (if applicable)

#### Issue 16: Performance & Security Review
- Code review for security best practices
- Input validation and sanitization
- Connection pooling optimization
- Memory management for large workflows
- Logging without exposing sensitive data

**Effort:** ~70 hours

---

### Phase 6: Community Handoff & Final Polish (Week 16)

**Goals:**
- Prepare for open-source release
- Enable community adoption
- Final optimization and bug fixes

**Deliverables:**

1. **Release Preparation**
   - Final code review and refactoring
   - Update CHANGELOG with all 11 API operations
   - Create GitHub release with feature summary
   - Version bump (e.g., v1.0.0 for Workflow APIs)

2. **Community Onboarding**
   - Create "Getting Started" tutorial video (optional)
   - Publish blog post on Zowe project site
   - Prepare presentation for Zowe community meeting
   - Answer initial community questions and feedback

3. **Maintenance Readiness**
   - Document known limitations
   - Create GitHub issue templates for bug reports
   - Set up project maintainer transition plan
   - Backlog for future enhancements

**Effort:** ~40 hours

---

## Work Breakdown Structure (WBS)

### Summary Effort Allocation

| Phase | Duration | Effort Hours | Status |
|---|---|---|---|
| Phase 1: Design & Setup | Weeks 1-3 | 50 | Planning |
| Phase 2: P0 Core APIs | Weeks 4-6 | 80 | Implementation |
| Phase 3: P1 Automation APIs | Weeks 7-9 | 75 | Implementation |
| Phase 4: P2 Archive APIs | Weeks 10-12 | 60 | Implementation |
| Phase 5: Testing & Documentation | Weeks 13-15 | 70 | QA & Documentation |
| Phase 6: Release & Handoff | Week 16 | 40 | Final |
| **Total** | **16 weeks (4 months)** | **375 hours** | - |

### Daily/Weekly Breakdown

- **Week:** 40-50 hours (typical development velocity)
- **Daily:** 8-10 hours focused development
- **Buffers:** Built-in for code reviews, meetings, blockers

---

## Technical Approach

### Architecture

```
┌─────────────────────────────────────────┐
│   Zowe Java SDK Workflow APIs           │
├─────────────────────────────────────────┤
│ ● WorkflowClient (main entry point)     │
│ ● WorkflowOperations (11 operations)    │
├─────────────────────────────────────────┤
│ ● Request/Response Models               │
│ ● Builders & Validators                 │
│ ● Error Handling & Mapping              │
├─────────────────────────────────────────┤
│ ● HTTP Client Integration                │
│ ● Authentication & Authorization        │
│ ● Connection Pooling                    │
├─────────────────────────────────────────┤
│ Zowe SDK Core (HTTP, Auth, Logging)     │
└─────────────────────────────────────────┘
```

### Key Design Patterns

1. **Builder Pattern** for complex request objects (CreateWorkflow, StartWorkflow)
2. **Fluent API** for chainable method calls
3. **Exception Hierarchy** for precise error handling
4. **Immutable Models** for thread safety
5. **Async Support** for long-running operations (StartWorkflow with notifications)

### Technology Stack

- **Language:** Java 11+
- **Build:** Maven 3.6+
- **Testing:** JUnit 5, Mockito, WireMock for HTTP mocking
- **Logging:** SLF4J with Logback
- **HTTP Client:** HttpClient (or Zowe SDK's existing HTTP client)
- **JSON Processing:** Jackson (or Zowe SDK's standard)

---

## Success Criteria & Metrics

### Code Quality
- **Coverage:** >85% overall code coverage
- **Complexity:** Cyclomatic complexity <10 for methods
- **SonarQube Rating:** A or better
- **Code Review:** 2+ maintainer approvals per PR

### Functionality
- **API Operations:** All 11 operations fully implemented and tested
- **Error Handling:** All HTTP error codes properly mapped
- **Data Models:** Complete parity with z/OSMF REST spec
- **Backward Compatibility:** No breaking changes to SDK

### Documentation
- **JavaDoc:** 100% public API coverage
- **Examples:** 7+ runnable sample scenarios
- **User Guide:** Getting started in <5 minutes
- **Architecture:** Clear design decision records

### Community Impact
- **Adoption:** Used by Java developers for workflow automation
- **Issues:** Responsive to community feedback
- **Contributions:** Foundation for future z/OSMF API additions

---

## Risk Mitigation

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| z/OSMF API specification changes | Low | Medium | Monitor upstream changes, version management |
| Complex nested response structures | Medium | Medium | Thorough design phase, extensive testing |
| Java SDK architecture unfamiliarity | Medium | Low | Pair programming with maintainers |
| Integration test environment unavailable | Low | High | Use WireMock for comprehensive mocking |
| Scope creep (other Zowe APIs) | Medium | High | Clear issue scope, prioritization framework |

---

## Learning Outcomes for Contributor

By completing this project, the contributor will gain expertise in:

1. **z/OS and Mainframe Technologies**
   - z/OSMF REST services and workflows
   - z/OS job submission and management
   - Mainframe security models (SAF, RACF)

2. **Java Development at Scale**
   - Modern Java SDK design patterns
   - HTTP API client architecture
   - Async/non-blocking operations
   - Enterprise-grade error handling

3. **Open Source Development**
   - Linux Foundation project governance
   - Collaborative code review processes
   - Community engagement and support
   - Release management and versioning

4. **Testing & Quality Assurance**
   - Comprehensive test strategy
   - Mock HTTP server testing
   - Integration test design
   - Performance optimization

---

## Community & Ecosystem Impact

### Immediate Benefits
- **Java Developers:** Access to z/OSMF workflows from modern Java applications
- **Automation Teams:** Ability to build sophisticated z/OS automation in Java
- **DevOps Pipelines:** Integration of z/OS workflow automation into CI/CD

### Long-term Vision
- **Foundation for Future APIs:** Establishes patterns for other z/OSMF REST APIs
- **Zowe SDK Completeness:** Moves closer to comprehensive z/OSMF coverage
- **Mainframe Modernization:** Enables younger developers to work with z/OS
- **Hybrid Cloud:** Supports z/OS integration in hybrid cloud architectures

### Deliverables to Community
- Open-source Java library (Apache 2.0 license)
- Complete documentation and examples
- Contribution pathway for future enhancements
- Reference implementation for other SDK languages

---

## Acceptance Criteria Checklist

### Phase 1: ✓ Design & Setup Complete
- [ ] Architecture Decision Record approved by maintainers
- [ ] Java API design document finalized
- [ ] Development environment fully configured
- [ ] Zowe SDK repository cloned and analyzed

### Phase 2-4: ✓ All 11 API Operations Implemented
- [ ] CreateWorkflow operation with builder support
- [ ] GetWorkflowProperties with complex nested structures
- [ ] ListWorkflows with filtering
- [ ] StartWorkflow with automation control
- [ ] CancelWorkflow operation
- [ ] DeleteWorkflow operation
- [ ] RetrieveWorkflowDefinition operation
- [ ] ArchiveWorkflow operation
- [ ] ListArchivedWorkflows operation
- [ ] GetArchivedWorkflowProperties operation
- [ ] DeleteArchivedWorkflow operation

### Phase 5: ✓ Testing & Documentation Complete
- [ ] >85% code coverage achieved
- [ ] All 11 operations have >90% coverage
- [ ] Integration tests pass with mock server
- [ ] JavaDoc complete for all public APIs
- [ ] 7+ runnable examples provided
- [ ] README updated with quick-start guide

### Phase 6: ✓ Release & Handoff Complete
- [ ] Final code review completed
- [ ] All PR comments addressed
- [ ] Release notes and CHANGELOG updated
- [ ] Community communication plan executed
- [ ] Maintainer transition completed

---

## Timeline Visualization

```
Week:    1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16
────────────────────────────────────────────────────────
Phase 1: [Design & Setup]
         └─────────────┘
Phase 2:             [P0 Core APIs]
                     └──────────────┘
Phase 3:                        [P1 Auto APIs]
                                └──────────────┘
Phase 4:                                   [P2 Archive]
                                           └──────────────┘
Phase 5:                                              [Test & Docs]
                                                      └──────────────┘
Phase 6:                                                         [Release]
                                                                 └─┘
```

---

## Prerequisites & Onboarding

### Required Knowledge
- Java 11+ programming
- REST API design and consumption
- Maven build system
- Git version control
- Understanding of z/OS fundamentals (helpful but learnable)

### Environment Setup
1. JDK 11+ installed
2. Maven 3.6+ installed
3. Git configured with GitHub access
4. IDE: IntelliJ IDEA or Eclipse (recommended)
5. Docker for WireMock testing environment

### Project Access
- Fork Zowe Java SDK repository
- Create feature branch: `feature/workflow-apis`
- Configure upstream remote for sync
- Join Zowe project Slack for communication

### Mentoring & Support
- Assigned project maintainer for guidance
- Weekly sync calls with Zowe team
- Code review support from maintainers
- Access to z/OSMF documentation and resources

---

## Conclusion

This comprehensive 3-4 month project represents a significant enhancement to the Zowe Java SDK, bringing enterprise-grade workflow automation capabilities to Java developers targeting z/OS. By following this structured approach, the contributor will:

1. Deliver production-ready Workflow API support
2. Gain deep expertise in mainframe technology and modern Java practices
3. Contribute meaningfully to the open-source community
4. Create a foundation for future z/OSMF API implementations
5. Enable the broader adoption of z/OS in hybrid cloud environments

The project balances technical depth with community engagement, ensuring both high-quality code delivery and knowledge transfer to the Zowe maintainers and user community.

---

**Document Version:** 1.0  
**Last Updated:** May 3, 2026  
**Status:** Proposal - Ready for Review
