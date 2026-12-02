# Software Requirements Specification (SRS)

## PR Guardian

| Specification | Value |
| --- | --- |
| Document ID | SRS-PRG-1.0 |
| Document Version | 1.0 — Draft for Review |
| Target Software Version | MVP 1.0 |
| Product Type | Developer Tool |
| Product Scope | Pull Request Analysis and Documentation Consistency |
| Initially Supported Language | Python |
| Initial Platform | GitHub |
| Document Format | Based on the SRS structure presented in *Software Engineering* by Ian Sommerville |

---

## 2. Introduction

### 2.1 Need for the System

During software development, changing one part of the code may affect other parts of the project. These effects are not always immediately visible.

For example:

- Changing a function parameter may make its Docstring inconsistent with the actual function signature.
- Changing the structure or behavior of a feature may make existing code examples in the README outdated.
- Code changes may introduce code quality issues or violations of programming conventions.
- Developers may overlook some of these problems when reviewing a Pull Request.

Static analysis tools such as Ruff can identify certain code quality issues. However, checking the consistency between source code and documentation is also important.

PR Guardian is designed to combine Pull Request change analysis, code quality checking, and the detection of selected inconsistencies between source code and documentation.

### 2.2 Objectives and Scope

**Objectives**

1. Automatically analyze Pull Request changes.
2. Identify selected code quality issues.
3. Detect inconsistencies between actual code structures and documentation.
4. Aggregate findings from different analysis tools.
5. Generate structured and understandable reports.
6. Provide optional AI-based explanations and correction recommendations.

**In Scope (Version 1.0)**

- Analysis of GitHub Pull Requests.
- Initial support for Python.
- Retrieval of Pull Request information and Diff.
- Code quality analysis using Ruff.
- Signature and Docstring analysis using Python AST.
- Analysis of selected code examples in README files.
- Aggregation of findings into a common structure.
- Generation of Markdown reports.
- Delivery of analysis results through GitHub Actions.
- Optional support for an AI module.

**Out of Scope (Version 1.0)**

- Support for other programming languages.
- GitLab and other code hosting platforms.
- An independent web dashboard.
- Permanent storage of analysis history in a database.
- Comprehensive Dependency Impact Analysis.
- Complete detection of API Breaking Changes.
- Automatic execution of code retrieved from repositories.
- Automatic modification of source code or documentation.
- Training or hosting a dedicated AI model.

### 2.3 Stakeholders

| Stakeholder | Interest |
| --- | --- |
| Developer | Identifying Pull Request issues before merging |
| Code Reviewer | Receiving additional information for reviewing changes |
| Repository Maintainer | Maintaining project quality and consistency |
| Project Owner | Reducing problems caused by inconsistent changes |
| Development Team | Developing and maintaining the tool |
| Tester | Verifying the correctness of analysis rules |

### 2.4 Product Vision

PR Guardian is a Pull Request analysis tool that helps developers identify potential problems caused by code changes before those changes are merged.

In its initial version, the product focuses on Python project analysis, code quality checking, and documentation consistency.

In the long term, the product aims to evolve toward Pull Request Impact Analysis, enabling the system to identify not only direct changes but also other parts of the project that may be affected by those changes.

### 2.5 Constraints and Limitations

| ID | Constraint |
| --- | --- |
| C-1 | Python is the primary implementation language. |
| C-2 | GitHub is the code management platform supported in the MVP. |
| C-3 | The initial execution environment is GitHub Actions. |
| C-4 | Python code structure analysis is performed using Python AST. |
| C-5 | Code quality analysis is performed using Ruff. |
| C-6 | The primary system report is generated in Markdown format. |
| C-7 | The core analysis must not have a mandatory dependency on an AI service. |
| C-8 | Using models that require dedicated GPU resources or paid services must not be a prerequisite for running the MVP. |
| C-9 | The system must not automatically execute arbitrary repository code during analysis. |
| C-10 | The analysis scope is limited to explicitly supported languages and patterns. |

### 2.6 Assumptions

| ID | Assumption |
| --- | --- |
| A-1 | The target repository is hosted on GitHub. |
| A-2 | The developer has the necessary permissions to run GitHub Actions. |
| A-3 | The target repository contains Python files. |
| A-4 | Supported Docstring formats and patterns are defined in advance. |
| A-5 | README files contain identifiable Markdown code blocks. |
| A-6 | The MVP is tested on small and medium-sized repositories and typical Pull Requests. |
| A-7 | The project is developed by a single developer with limited time and resources. |
| A-8 | AI output is advisory, and the final decision remains with the developer. |

---

## 3. Glossary

| Term | Definition |
| --- | --- |
| Repository | A storage location for project files, source code, and development history. |
| Pull Request (PR) | A request to merge changes from one branch into another branch. |
| Diff | A representation of differences between two versions of files or source code. |
| Base Commit | The reference commit against which changes are compared. |
| Head Commit | The latest commit containing the Pull Request changes. |
| Static Analysis | Examining source code without executing the program. |
| Ruff | A Python static analysis and code quality tool. |
| Python AST | A structural representation of Python source code in the form of an Abstract Syntax Tree. |
| Signature | The definition of a function's structure, including its parameters and related information. |
| Docstring | A documentation string contained within a Python module, class, or function. |
| Documentation Drift | An inconsistency between documentation and the actual state of the source code. |
| Markdown | A lightweight markup language used for writing documentation. |
| Finding | An identified issue or inconsistency produced by an analysis module. |
| Severity | The importance level assigned to a Finding. |
| Confidence | The degree of certainty associated with an analysis result. |
| Evidence | Supporting information used to establish a Finding. |
| Recommendation | A suggested correction or further investigation. |
| GitHub Actions | A GitHub service for automatically executing workflows. |
| Workflow | A set of automated steps executed in response to specified events. |
| AI Module | An artificial intelligence-based module used for explanations and recommendations. |
| MVP | Minimum Viable Product; the minimum usable version of a product. |
| SRS | Software Requirements Specification; a document describing software requirements. |

---

## 4. User Requirements Definition

This section describes the services expected by users without specifying implementation details.

### 4.1 Developer

| ID | User Requirement | Priority |
| --- | --- | --- |
| UR-1.1 | The developer shall be able to enable PR Guardian for their GitHub repository. | Essential |
| UR-1.2 | The developer shall be able to trigger automatic analysis by creating or updating a Pull Request. | Essential |
| UR-1.3 | The developer shall be able to view a summary of changes and modified files in the analysis results. | Essential |
| UR-1.4 | The developer shall be able to view identified code quality issues. | Essential |
| UR-1.5 | The developer shall be able to view supported inconsistencies between function Signatures and Docstrings. | Essential |
| UR-1.6 | The developer shall be able to view detectable inconsistencies in selected README code examples. | Essential |
| UR-1.7 | The developer shall be able to view the location and evidence associated with each Finding. | Essential |
| UR-1.8 | The developer shall be able to access the final analysis report. | Essential |
| UR-1.9 | The developer shall be able to view additional explanations and recommendations when AI is enabled. | Optional |
| UR-1.10 | The developer shall be able to decide whether to accept or reject suggested corrections. | Essential |

### 4.2 Code Reviewer

| ID | User Requirement | Priority |
| --- | --- | --- |
| UR-2.1 | The code reviewer shall be able to review Pull Request analysis results. | Essential |
| UR-2.2 | The code reviewer shall be able to view Findings categorized by issue type and severity. | Essential |
| UR-2.3 | The code reviewer shall be able to examine the evidence associated with each Finding. | Essential |
| UR-2.4 | The code reviewer shall be able to distinguish AI recommendations from deterministic analysis results. | Conditional on AI being enabled |

### 4.3 Repository Maintainer

| ID | User Requirement | Priority |
| --- | --- | --- |
| UR-3.1 | The repository maintainer shall be able to enable automatic analysis through the repository Workflow. | Essential |
| UR-3.2 | The repository maintainer shall be able to view the execution status of the analysis. | Essential |
| UR-3.3 | The repository maintainer shall be able to access the analysis report within the GitHub environment. | Essential |

---

## 6. System Requirements Specification

This section describes the system's expected behavior in terms of detailed, implementable, and testable requirements.

### 6.1 Business Rules

| ID | Business Rule |
| --- | --- |
| BR-1 | In the MVP, the system shall analyze only Python files and supported documentation. |
| BR-2 | Analysis shall be performed based on the Base and Head versions specified in the Pull Request. |
| BR-3 | Unsupported files shall not be reported as successfully analyzed files. |
| BR-4 | Every generated Finding shall include a Detection Source. |
| BR-5 | Findings produced by deterministic analysis shall be distinguished from AI recommendations. |
| BR-6 | If an analysis module fails, successful results from other modules shall be preserved. |
| BR-7 | The main report shall be generated even when AI is disabled. |
| BR-8 | The system shall not apply suggested changes to the code without developer approval. |
| BR-9 | The system shall not execute arbitrary retrieved code when analyzing README files or repositories. |
| BR-10 | Only documentation patterns and structures explicitly defined as supported shall be analyzed. |

### 6.2 Functional Requirements

#### 6.2.1 Pull Request Retrieval and Processing

| ID | Functional Requirement | Priority |
| --- | --- | --- |
| FR-1.1 | The system shall be triggered by GitHub Pull Request creation or update events. | Essential |
| FR-1.2 | The system shall retrieve the main Pull Request information, including its identifier, title, repository, base branch, and target branch. | Essential |
| FR-1.3 | The system shall retrieve the Base Commit and Head Commit identifiers. | Essential |
| FR-1.4 | The system shall retrieve or generate the Diff between the base version and the new version. | Essential |
| FR-1.5 | The system shall identify added, modified, and deleted files. | Essential |
| FR-1.6 | The system shall categorize files based on their type and extension. | Essential |
| FR-1.7 | The system shall forward analyzable files to the appropriate analysis modules. | Essential |

#### 6.2.2 Code Quality Analysis

| ID | Functional Requirement | Priority |
| --- | --- | --- |
| FR-2.1 | The system shall be able to execute Ruff on supported Python files. | Essential |
| FR-2.2 | The system shall retrieve Ruff execution results. | Essential |
| FR-2.3 | The system shall extract information about each issue from Ruff output. | Essential |
| FR-2.4 | The system shall convert Ruff output into standardized Findings. | Essential |
| FR-2.5 | Each Finding shall include the issue type, description, file path, and line number when provided by the source output. | Essential |

#### 6.2.3 Python Code Structure Analysis

| ID | Functional Requirement | Priority |
| --- | --- | --- |
| FR-3.1 | The system shall process supported Python files using Python AST. | Essential |
| FR-3.2 | The system shall identify supported function and class definitions. | Essential |
| FR-3.3 | The system shall extract function Signatures. | Essential |
| FR-3.4 | The system shall extract function parameters. | Essential |
| FR-3.5 | The system shall extract function Docstrings. | Essential |
| FR-3.6 | The system shall extract documented parameters from Docstrings. | Essential |
| FR-3.7 | The system shall compare function Signature parameters with documented parameters in the Docstring. | Essential |
| FR-3.8 | The system shall identify parameters present in the Signature but missing from the Docstring. | Essential |
| FR-3.9 | The system shall identify parameters documented in the Docstring but missing from the Signature. | Essential |
| FR-3.10 | The system shall generate a Finding for each detected inconsistency, including the file path and function definition location. | Essential |
| FR-3.11 | The system shall report or skip cases that cannot be analyzed due to structural limitations as unsupported cases. | Important |

#### 6.2.4 README Analysis

| ID | Functional Requirement | Priority |
| --- | --- | --- |
| FR-4.1 | The system shall identify the README file in the repository. | Essential |
| FR-4.2 | The system shall extract Markdown code blocks. | Essential |
| FR-4.3 | The system shall distinguish Python code blocks from blocks written in other languages. | Essential |
| FR-4.4 | The system shall structurally analyze selected and supported code examples. | Essential |
| FR-4.5 | The system shall report detectable inconsistencies between code examples and the actual project structure. | Essential |
| FR-4.6 | The system shall record the location of the relevant code block or section in the README within the Finding. | Important |
| FR-4.7 | The system shall not automatically execute README code examples during analysis. | Essential |

#### 6.2.5 Finding Aggregation

| ID | Functional Requirement | Priority |
| --- | --- | --- |
| FR-5.1 | The system shall receive analysis outputs from all analysis modules. | Essential |
| FR-5.2 | The system shall convert outputs from different modules into a common Finding structure. | Essential |
| FR-5.3 | Each Finding shall have a unique identifier within the scope of the corresponding analysis. | Essential |
| FR-5.4 | Each Finding shall have a Category. | Essential |
| FR-5.5 | Each Finding shall have a Severity. | Essential |
| FR-5.6 | Each Finding shall have a Title and Description. | Essential |
| FR-5.7 | Each Finding shall include a File Path and Line Number when source location information is available. | Essential |
| FR-5.8 | Each Finding shall include Evidence and a Detection Source. | Essential |
| FR-5.9 | The system shall be able to identify and manage duplicate Findings based on defined rules. | Important |
| FR-5.10 | The system shall be able to associate an optional Recommendation with a Finding. | Important |

#### 6.2.6 Artificial Intelligence Module

| ID | Functional Requirement | Priority |
| --- | --- | --- |
| FR-6.1 | The system may generate a summary of Pull Request changes using AI. | Optional |
| FR-6.2 | The system may generate additional explanations for selected Findings. | Optional |
| FR-6.3 | The system may provide suggestions for correcting documentation. | Optional |
| FR-6.4 | The system shall distinguish AI-generated output from deterministic Findings. | Essential when AI is enabled |
| FR-6.5 | The system shall continue deterministic analysis when the AI service is unavailable. | Essential |
| FR-6.6 | The system shall not apply AI suggestions without developer approval. | Essential |
| FR-6.7 | The system shall be able to indicate whether the AI module is disabled or has failed in the report. | Important |

#### 6.2.7 Report Generation

| ID | Functional Requirement | Priority |
| --- | --- | --- |
| FR-7.1 | The system shall generate a Markdown report after completing the analysis. | Essential |
| FR-7.2 | The report shall display the main Pull Request information. | Essential |
| FR-7.3 | The report shall display the total number of identified Findings. | Essential |
| FR-7.4 | The report shall categorize Findings by Category and Severity. | Essential |
| FR-7.5 | The report shall display the title, description, location, and evidence of each Finding. | Essential |
| FR-7.6 | The report shall identify the Detection Source of each Finding. | Essential |
| FR-7.7 | The report shall display the success or failure status of analysis modules. | Important |
| FR-7.8 | The report shall display AI recommendations in a separate section when AI is enabled. | Conditional on AI being enabled |
| FR-7.9 | The report shall be generated even when AI is disabled or fails. | Essential |

#### 6.2.8 GitHub Integration

| ID | Functional Requirement | Priority |
| --- | --- | --- |
| FR-8.1 | The system shall support executing analysis through GitHub Actions. | Essential |
| FR-8.2 | The system shall make the Workflow execution result visible within GitHub. | Essential |
| FR-8.3 | The system shall be able to publish the Markdown report as an accessible Workflow artifact. | Essential |
| FR-8.4 | The system may display an analysis summary within the Pull Request. | Important |
| FR-8.5 | The system shall indicate failure or incomplete analysis status when processing errors occur. | Essential |

### 6.3 Non-Functional Requirements

#### 6.3.1 Performance

| ID | Non-Functional Requirement | Priority |
| --- | --- | --- |
| NFR-P1 | The system shall be able to analyze a predefined small test repository within a measurable execution time. | Essential |
| NFR-P2 | Analysis execution should focus on files relevant to the Pull Request whenever possible. | Essential |
| NFR-P3 | The system should avoid unnecessary processing of unchanged files unless a specific rule requires them. | Important |

The target execution time will be recorded after measurements are performed on the test repository under defined hardware conditions.

#### 6.3.2 Reliability

| ID | Non-Functional Requirement | Priority |
| --- | --- | --- |
| NFR-R1 | Failure of one analysis module shall not cause successful results from other modules to be discarded. | Essential |
| NFR-R2 | The system shall handle file processing errors. | Essential |
| NFR-R3 | The analysis execution status shall be indicated in the report when analysis fails. | Essential |
| NFR-R4 | AI unavailability shall not prevent generation of the main report. | Essential |

#### 6.3.3 Security

| ID | Non-Functional Requirement | Priority |
| --- | --- | --- |
| NFR-S1 | The system shall use only the GitHub Actions permissions required for its operation. | Essential |
| NFR-S2 | Sensitive information such as Tokens and API Keys shall not be included in source code or public reports. | Essential |
| NFR-S3 | The system shall not execute source code retrieved from a repository solely for analysis purposes. | Essential |
| NFR-S4 | Data sent to AI services shall be managed according to the project's configuration and privacy policies. | Essential when AI is enabled |

#### 6.3.4 Maintainability and Extensibility

| ID | Non-Functional Requirement | Priority |
| --- | --- | --- |
| NFR-M1 | Analysis modules shall be separated from one another. | Essential |
| NFR-M2 | Adding a new analysis tool shall not require fundamental changes to the Finding model. | Essential |
| NFR-M3 | Analysis rules shall be independent and testable. | Essential |
| NFR-M4 | The source code shall have an understandable structure and naming conventions. | Essential |
| NFR-M5 | Project configurations and dependencies shall be documented. | Essential |

#### 6.3.5 Testability

| ID | Non-Functional Requirement | Priority |
| --- | --- | --- |
| NFR-T1 | The main modules shall have automated tests. | Essential |
| NFR-T2 | Signature/Docstring rules shall be tested using positive and negative examples. | Essential |
| NFR-T3 | Conversion of Ruff output into Findings shall be testable. | Essential |
| NFR-T4 | Report generation shall be tested with inputs containing Findings and inputs containing no Findings. | Essential |
| NFR-T5 | System behavior when AI is unavailable shall be tested. | Essential |

#### 6.3.6 Usability

| ID | Non-Functional Requirement | Priority |
| --- | --- | --- |
| NFR-U1 | The report shall have a readable and understandable structure. | Essential |
| NFR-U2 | Each Finding shall provide sufficient information for investigating the identified issue. | Essential |
| NFR-U3 | Error messages should identify the cause of failure as clearly as possible. | Important |
