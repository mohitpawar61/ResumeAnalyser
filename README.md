<div align="center">

# 📄 Resume Analyser AI

### AI-Powered Resume Analysis & ATS Matching REST API

**Java 21 · Spring Boot 3.5.6 · Spring AI 1.0.3 · Apache Tika 2.9.2**

![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.6-brightgreen?logo=springboot)
![Spring AI](https://img.shields.io/badge/Spring%20AI-1.0.3-6DB33F)
![Maven](https://img.shields.io/badge/Build-Maven-C71A36?logo=apachemaven)
![License](https://img.shields.io/badge/License-Educational-blue)
![Status](https://img.shields.io/badge/Status-Active%20Development-yellow)

<img src="https://raw.githubusercontent.com/mohitpawar61/ResumeAnalyser/master/docs/logo.svg" width="300" alt="Resume Analyser logo">



</div>

---

> ⚠️ **Honesty Note on This README**
> This repository, as of the current commit, is a **small, focused Spring Boot microservice** — a single controller with two AI-powered endpoints. It does **not** currently contain a database, security layer, Docker setup, frontend, service/repository layers, or Swagger docs. This README documents **only what exists in the codebase**. Sections from the standard enterprise template that don't apply (e.g., Database Design, Authentication, Docker) are explicitly marked **"Not present in current version"** rather than invented, and are instead listed under **Future Improvements**.

---

## 📌 Table of Contents

- [Executive Summary](#-executive-summary)
- [Project Overview](#-project-overview)
- [Why This Project Exists](#-why-this-project-exists)
- [Resume Highlights](#-resume-highlights)
- [ATS Keywords](#-ats-keywords)
- [Features](#-features)
- [Technology Stack](#-technology-stack)
- [Project Folder Structure](#-project-folder-structure)
- [Architecture](#-architecture)
- [Complete Request Lifecycle](#-complete-request-lifecycle)
- [Complete Application Flow](#-complete-application-flow)
- [Authentication & Security](#-authentication--security)
- [Database Design](#-database-design)
- [API Documentation](#-api-documentation)
- [Class Explanation](#-class-explanation)
- [Configuration](#-configuration)
- [External Integrations](#-external-integrations)
- [Installation Guide](#-installation-guide)
- [Docker](#-docker)
- [Deployment](#-deployment)
- [Testing](#-testing)
- [Validation](#-validation)
- [Exception Handling](#-exception-handling)
- [Logging](#-logging)
- [Performance](#-performance)
- [Challenges](#-challenges)
- [Future Improvements](#-future-improvements)
- [Troubleshooting](#-troubleshooting)
- [Interview Preparation](#-interview-preparation)
- [Developer Notes](#-developer-notes)
- [Quick Revision](#-quick-revision)
- [Project Explanation (Interview Answer)](#-project-explanation-interview-answer)
- [Contributing](#-contributing)
- [License](#-license)
- [Contact](#-contact)

---

## 🧭 Executive Summary

**What it does:** Resume Analyser is a stateless Spring Boot REST API that accepts an uploaded resume file (PDF, DOCX, TXT, and any format Apache Tika can parse), extracts its text, and sends it to an OpenAI model via **Spring AI** to produce a structured JSON analysis. It exposes two endpoints: one for general resume quality analysis, and one for ATS (Applicant Tracking System) compatibility scoring against a pasted job description.

**Who uses it:** Job seekers (via a frontend or Postman/cURL), recruitment tooling, or any client application that wants to bolt AI-based resume feedback onto a hiring workflow.

**Business problem:** Job seekers often don't know if their resume is well-written or whether it will pass an ATS keyword filter before a human ever sees it.

**Business solution:** Automate that feedback loop — upload a resume, get an instant, structured, AI-generated critique and ATS match score, without needing a human reviewer.

**Main features:** AI resume critique (skills, quality score, improvements, summary) and AI-based ATS keyword matching against a job description.

**Technical highlights:** Format-agnostic file parsing via Apache Tika, zero-boilerplate LLM integration via Spring AI's `ChatClient`, prompt-engineered strict-JSON responses, environment-variable-based secret management, and a minimal, stateless (no database) design.

---

## 📖 Project Overview

In simple English: you upload a resume file to this API. Behind the scenes, the app reads the text out of that file (no matter if it's a PDF, Word doc, or plain text), builds a carefully worded instruction (a "prompt") telling an AI model exactly what to look for and what JSON shape to reply with, sends that prompt to OpenAI, and hands the AI's JSON answer back to you. There are two "modes": a general resume review, and a job-description-specific ATS match check.

There is currently no database — nothing is saved between requests. Every call is independent (stateless).

---

## 🎯 Why This Project Exists

**Business requirement:** Give job seekers instant, actionable feedback on their resume without manual review.

**Business problem:** Manually reviewing resumes for quality and ATS-friendliness doesn't scale, and most job seekers don't have access to a career coach or recruiter feedback loop.

**Expected users:** Individual job seekers, career-coaching platforms, recruitment SaaS products, or student/university career portals that want to embed AI resume review.

**Use cases:**
- A user uploads their resume and immediately sees their key skills, an overall quality score out of 10, and three concrete improvement suggestions.
- A user pastes a specific job description alongside their resume and gets an ATS match percentage, plus exactly which keywords are matched vs. missing.

---

## 🏆 Resume Highlights

Recruiter-friendly bullet points for describing this project on a resume:

- Built and deployed a Spring Boot 3.5.6 / Java 21 REST API integrating **Spring AI** with OpenAI's GPT models to deliver structured, AI-generated resume analysis.
- Designed a **multipart file-upload pipeline** using **Apache Tika** to extract text from arbitrary document formats (PDF, DOCX, TXT, and 1000+ others) without manual format-specific parsing logic.
- Engineered strict prompt templates (Java text blocks) to constrain LLM output to a **predictable, parseable JSON schema**, avoiding downstream parsing failures.
- Implemented an **ATS (Applicant Tracking System) simulation endpoint** that compares resume content against a job description and returns a quantified match score with matched/missing keyword breakdowns.
- Configured secure, environment-variable-driven API key management (`OPEN_API_KEY`) to avoid hardcoded secrets, following 12-factor app principles.
- Set up CORS (`@CrossOrigin("*")`) to support consumption from any frontend client.
- Maintained a stateless, dependency-light architecture (no database) suitable for lightweight microservice deployment.

---

## 🔑 ATS Keywords

Keywords naturally present in this project's tech stack and domain (useful for tailoring your own resume/LinkedIn around this project):

`Java 21` · `Spring Boot` · `Spring MVC` · `Spring AI` · `RESTful API Design` · `REST Controllers` · `Multipart File Upload` · `Apache Tika` · `Document Parsing` · `OpenAI API Integration` · `Large Language Model (LLM) Integration` · `Prompt Engineering` · `JSON Schema Design` · `Maven` · `Microservice Architecture` · `Stateless API Design` · `CORS Configuration` · `Environment Variable Configuration` · `Applicant Tracking System (ATS)` · `AI-Powered Applications` · `Backend Development` · `API Design` · `Git / GitHub`

---

## ✨ Features

### 1. Resume Analysis (`POST /api/resume/analyze`)

| | |
|---|---|
| **Purpose** | Give a user a general AI critique of their uploaded resume. |
| **Business value** | Replaces manual resume review with instant, consistent, AI-generated feedback. |
| **Technical implementation** | `MultipartFile` is parsed to plain text via `Tika#parseToString`, injected into a strict-JSON prompt template, and sent through Spring AI's `ChatClient` to OpenAI. |
| **Related classes** | `ResumeController` |
| **Related APIs** | `POST /api/resume/analyze` |
| **Related database tables** | None — this project has no database. |

**Returned JSON shape (from the AI, per the prompt contract):**
```json
{
  "keySkills": ["Java", "Spring Boot"],
  "resumeQuality": 8,
  "improvements": [
    "Add measurable achievements",
    "Improve project descriptions",
    "Add stronger summary section"
  ],
  "summary": "Strong backend profile with microservices experience"
}
```

### 2. ATS Compatibility Check (`POST /api/resume/ats-check`)

| | |
|---|---|
| **Purpose** | Score how well a resume matches a specific job description, the way an ATS would filter candidates. |
| **Business value** | Lets a job seeker tailor their resume to a specific job posting before applying, increasing the odds of passing automated screening. |
| **Technical implementation** | Both the parsed resume text and the raw job-description string are injected into a second prompt template instructing the AI to act as "an expert ATS analyzer" and return a scored JSON comparison. |
| **Related classes** | `ResumeController` |
| **Related APIs** | `POST /api/resume/ats-check` |
| **Related database tables** | None — this project has no database. |

**Returned JSON shape:**
```json
{
  "atsScore": 72,
  "matchedKeywords": ["Java", "Spring Boot"],
  "missingKeywords": ["Docker", "Kubernetes"],
  "summary": "Short paragraph summary of the match"
}
```

### 3. Universal Document Parsing (Apache Tika)

| | |
|---|---|
| **Purpose** | Accept resumes in whatever format the user has them in. |
| **Business value** | Removes friction — users don't need to convert their file to a specific format first. |
| **Technical implementation** | A single `Tika` instance (`tika-core` + `tika-parsers-standard-package`) auto-detects file type via content signature (not extension) and extracts plain text. |
| **Related classes** | `ResumeController` (instantiates `private final Tika tika = new Tika();`) |

### 4. Configurable File Upload Limits

| | |
|---|---|
| **Purpose** | Prevent oversized uploads from overwhelming the server. |
| **Business value** | Basic denial-of-service / resource-abuse protection at the framework level. |
| **Technical implementation** | Set via `spring.servlet.multipart.max-file-size` (10MB) and `spring.servlet.multipart.max-request-size` (15MB) in `application.properties`. |
| **Related classes** | N/A — Spring Boot auto-configuration, not custom code. |

---

## 🛠 Technology Stack

| Technology | What It Is | Why Used Here | Advantages | Alternative |
|---|---|---|---|---|
| **Java 21** | LTS version of the Java language/runtime. | Modern language features (text blocks used for prompts), long-term support. | Performance, strong typing, huge ecosystem. | Kotlin, newer Java LTS versions |
| **Spring Boot 3.5.6** | Opinionated framework for building production-ready Spring applications with minimal config. | Provides the web server, dependency injection, auto-configuration, and multipart file handling out of the box. | Convention over configuration, embedded server, huge community. | Micronaut, Quarkus |
| **Spring MVC** (`spring-boot-starter-web`) | Spring's web/REST layer, included transitively via the web starter. | Powers the `@RestController` used to expose the two endpoints. | Mature, well-documented, annotation-driven routing. | JAX-RS, WebFlux (reactive) |
| **Spring AI 1.0.3** (`spring-ai-starter-model-openai`) | Spring's abstraction layer for calling LLM providers. | Provides `ChatClient` for calling OpenAI without hand-writing HTTP/auth/JSON serialization. | Model-agnostic API, less boilerplate, fluent builder syntax. | LangChain4j, raw OpenAI SDK/HTTP calls |
| **OpenAI (GPT models)** | The actual LLM provider used for analysis. | Generates the resume critique and ATS scoring text. | High-quality structured text generation. | Google Gemini, Anthropic Claude, local LLMs |
| **Apache Tika 2.9.2** (`tika-core`, `tika-parsers-standard-package`) | Universal document content-detection and text-extraction library. | Converts uploaded resume files (any format) into plain text for the AI prompt. | Format auto-detection, supports 1000+ file types with one API call. | Apache PDFBox (PDF-only), docx4j (Word-only) |
| **Maven** | Build automation and dependency management tool. | Manages dependencies (`pom.xml`), builds the JAR, runs the app via the Spring Boot plugin. | Wide ecosystem, standardized project layout, wrapper (`mvnw`) included for no-install builds. | Gradle |
| **Git / GitHub** | Version control and code hosting. | Source control and public hosting for this repository. | Industry standard, integrates with CI/CD. | GitLab, Bitbucket |
| **JUnit 5** (`spring-boot-starter-test`) | Testing framework, included as a test-scope dependency. | Backs the Spring context-load test. | Standard for Java testing, integrates with Spring Boot Test. | TestNG |

> **Not present in this codebase:** Spring Security, JWT, MySQL/PostgreSQL, Redis, Kafka, Swagger/OpenAPI, Lombok, Mockito (imported transitively via the test starter but not actually used in any test class), Hibernate/Spring Data JPA, Docker. These are called out honestly rather than assumed — see [Future Improvements](#-future-improvements).

---

## 📁 Project Folder Structure

```
ResumeAnalyser/
├── pom.xml                                          # Maven build file — dependencies & plugin config
├── mvnw / mvnw.cmd                                  # Maven wrapper scripts (build without local Maven install)
├── .gitignore                                       # Standard Spring Boot / IDE ignore rules
├── .gitattributes
├── .mvn/
│   └── wrapper/                                     # Maven wrapper jar/config
├── README.md                                        # Project documentation
└── src/
    ├── main/
    │   ├── java/com/cfs/ResumeAnalyser/
    │   │   ├── ResumeAnalyserApplication.java       # @SpringBootApplication entry point (main method)
    │   │   └── ResumeController.java                # @RestController — both API endpoints, Tika parsing, AI calls
    │   └── resources/
    │       └── application.properties                # App name, file-size limits, OpenAI API key binding
    └── test/
        └── java/com/cfs/ResumeAnalyser/
            └── ResumeAnalyserApplicationTests.java   # Spring context-load smoke test
```

**Package responsibilities:**
- `com.cfs.ResumeAnalyser` (root package) — contains everything: the application entry point and the single controller. There is currently no sub-package split (no `controller/`, `service/`, `dto/`, `entity/`, `repository/`, `config/`, or `exception/` packages).

---

## 🏗 Architecture

### High-Level Architecture

```mermaid
flowchart LR
    Client[Client<br/>Browser / Postman / Frontend] -->|multipart/form-data POST| Controller[ResumeController<br/>@RestController]
    Controller -->|InputStream| Tika[Apache Tika<br/>parseToString]
    Tika -->|Plain Text| Prompt[Prompt Builder<br/>Java Text Block]
    Prompt -->|Formatted Prompt| ChatClient[Spring AI ChatClient]
    ChatClient -->|HTTPS| OpenAI[OpenAI API<br/>Chat Completions]
    OpenAI -->|AI JSON Response| ChatClient
    ChatClient -->|content string| Controller
    Controller -->|JSON Map| Client
```

### Component Diagram

```mermaid
graph TD
    A[ResumeAnalyserApplication<br/>Spring Boot Entry Point] --> B[Spring Context]
    B --> C[ResumeController]
    C --> D[Tika instance]
    C --> E[ChatClient<br/>wraps OpenAiChatModel]
    E --> F[OpenAiChatModel<br/>auto-configured by Spring AI]
    F --> G[OpenAI HTTP Client]
```

### Package Diagram

```mermaid
graph TD
    Root["com.cfs.ResumeAnalyser (single package)"]
    Root --> App[ResumeAnalyserApplication.java]
    Root --> Ctrl[ResumeController.java]
```

### Deployment Diagram (current state)

```mermaid
graph LR
    subgraph Host Machine / JVM
        App[ResumeAnalyser.jar<br/>Embedded Tomcat :8080]
    end
    Client[Client] -->|HTTP| App
    App -->|HTTPS| OpenAI[api.openai.com]
```

> There is currently no containerization, load balancer, or multi-instance deployment topology defined in the repository — this diagram reflects a single-JVM deployment as-is.

---

## 🔄 Complete Request Lifecycle

Using `POST /api/resume/analyze` as the example:

1. **Browser/Client** sends a `multipart/form-data` `POST` request to `http://localhost:8080/api/resume/analyze` with a `file` field.
2. **Embedded Tomcat** receives the HTTP request and hands it to Spring MVC's `DispatcherServlet`.
3. **Spring MVC routing** matches the request to `ResumeController#analyser`, based on `@RequestMapping("/api/resume")` + `@PostMapping("/analyze")`.
4. **Parameter binding**: Spring binds the uploaded file to the `MultipartFile file` parameter via `@RequestParam("file")`.
5. *(No DTO layer exists — the file is used directly; there is no request DTO or bean validation annotation in this project.)*
6. **Service logic (inline in controller)**:
   - `tika.parseToString(file.getInputStream())` extracts plain text from the file.
   - A Java text block builds the AI prompt, injecting the extracted text via `.formatted(content)`.
   - `chatClient.prompt().user(prompt).call().content()` sends the prompt to OpenAI and retrieves the text response.
7. *(No repository/database layer exists — nothing is persisted.)*
8. **Response construction**: the AI's raw JSON string is wrapped in `Map.of("analysis", aiResponse)`.
9. **Serialization**: Spring's Jackson message converter serializes the `Map` to a JSON HTTP response body.
10. **Response** is sent back to the client with `200 OK` (on success) or a Spring Boot default error response (on exception, since there is no custom global exception handler).

---

## ⚙️ Complete Application Flow

- **Startup**: `ResumeAnalyserApplication.main()` calls `SpringApplication.run(...)`, which bootstraps the Spring context.
- **Bean creation**: Spring Boot auto-configuration creates the embedded Tomcat server, the `RestTemplate`/`WebClient` infrastructure Spring AI needs, and the `OpenAiChatModel` bean (auto-configured by the `spring-ai-starter-model-openai` starter based on `application.properties`).
- **Dependency Injection**: `ResumeController`'s constructor receives `OpenAiChatModel openAiChatModel` via constructor injection, then wraps it into a `ChatClient` with `ChatClient.create(openAiChatModel)`.
- **Configuration loading**: `application.properties` is loaded at startup; `spring.ai.openai.api-key=${OPEN_API_KEY}` resolves the API key from the environment variable `OPEN_API_KEY`.
- **Security initialization**: None — there is no Spring Security dependency in `pom.xml`, so no security filter chain is initialized.
- **Database connection**: None — no datasource is configured.
- **Request handling**: As described in [Complete Request Lifecycle](#-complete-request-lifecycle).
- **Response generation**: JSON response built and returned per request.
- **Shutdown**: Standard Spring Boot graceful shutdown of the embedded Tomcat server (no custom shutdown hooks are defined).

---

## 🔐 Authentication & Security

**Not present in current version.** There is no Spring Security dependency, no JWT implementation, no login/logout flow, and no role-based access control anywhere in this codebase. Both endpoints are **publicly accessible with no authentication**, and CORS is wide open via `@CrossOrigin("*")` on the controller.

This is explicitly listed under [Future Improvements](#-future-improvements) rather than invented here, since the rules for this documentation require only documenting what exists.

---

## 🗄 Database Design

**Not present in current version.** This project has **no database, no `spring-boot-starter-data-jpa`, no entities, no repositories, and no SQL scripts**. The application is fully stateless — each request is processed and the response is returned without persisting any data. There is nothing to save analysis history, user accounts, or resumes between requests.

---

## 📡 API Documentation

### 1. Analyze Resume

| Field | Value |
|---|---|
| **Method** | `POST` |
| **URL** | `/api/resume/analyze` |
| **Purpose** | Get a general AI-generated critique of an uploaded resume. |
| **Authentication** | None |
| **Headers** | `Content-Type: multipart/form-data` (set automatically by HTTP clients when using form-data) |
| **Parameters** | `file` (form-data, required) — the resume file to analyze |
| **Body** | Multipart form-data containing the `file` part |
| **Validation** | None explicit in code beyond Spring's built-in multipart size limits (`10MB` per file / `15MB` per request, from `application.properties`) |
| **Success Response** | `200 OK` — `{ "analysis": "<AI JSON string>" }` |
| **Error Response** | No custom exception handling exists; unhandled exceptions (e.g., unparsable file, missing `file` param, OpenAI API failure) will surface as Spring Boot's default error response (typically `500 Internal Server Error` or `400 Bad Request` depending on the failure point) |
| **Status Codes** | `200` success · `400`/`500` on failure (Spring Boot defaults — no custom mapping exists) |
| **Related Service** | Logic is inline in `ResumeController#analyser` (no separate service class) |
| **Related Repository** | None — no persistence layer |

**Example cURL:**
```bash
curl -X POST http://localhost:8080/api/resume/analyze \
  -F "file=@/path/to/resume.pdf"
```

**Example Success Response:**
```json
{
  "analysis": "{\"keySkills\":[\"Java\",\"Spring Boot\"],\"resumeQuality\":8,\"improvements\":[\"Add measurable achievements\",\"Improve project descriptions\",\"Add stronger summary section\"],\"summary\":\"Strong backend profile with microservices experience\"}"
}
```
> Note: `analysis` is a **JSON string**, not a nested JSON object — the client must `JSON.parse()` it separately, since the controller returns the raw AI text content as-is inside the `Map`.

---

### 2. ATS Compatibility Check

| Field | Value |
|---|---|
| **Method** | `POST` |
| **URL** | `/api/resume/ats-check` |
| **Purpose** | Score a resume's match against a specific job description, simulating an ATS filter. |
| **Authentication** | None |
| **Headers** | `Content-Type: multipart/form-data` |
| **Parameters** | `file` (form-data, required) — resume file; `jd` (form-data, required) — job description as plain text |
| **Body** | Multipart form-data containing `file` and `jd` parts |
| **Validation** | None explicit beyond Spring's multipart size limits |
| **Success Response** | `200 OK` — `{ "atsReport": "<AI JSON string>" }` |
| **Error Response** | No custom exception handling — Spring Boot default error responses on failure |
| **Status Codes** | `200` success · `400`/`500` on failure (defaults) |
| **Related Service** | Logic is inline in `ResumeController#analyzeATS` (no separate service class) |
| **Related Repository** | None — no persistence layer |

**Example cURL:**
```bash
curl -X POST http://localhost:8080/api/resume/ats-check \
  -F "file=@/path/to/resume.pdf" \
  -F "jd=We are looking for a Java developer with Spring Boot and REST API experience..."
```

**Example Success Response:**
```json
{
  "atsReport": "{\"atsScore\":72,\"matchedKeywords\":[\"Java\",\"Spring Boot\"],\"missingKeywords\":[\"Docker\",\"Kubernetes\"],\"summary\":\"Your resume matches 72% of the job requirements...\"}"
}
```

---

## 🧩 Class Explanation

### `ResumeAnalyserApplication`
- **Purpose**: Standard Spring Boot entry point.
- **Responsibilities**: Bootstraps the Spring application context via `SpringApplication.run(...)`.
- **Methods**: `main(String[] args)`.
- **Dependencies**: None beyond `spring-boot-starter-web` auto-configuration.
- **Interview explanation**: "This is the class annotated with `@SpringBootApplication`, which combines `@Configuration`, `@EnableAutoConfiguration`, and `@ComponentScan`. It's the single entry point that starts the embedded Tomcat server and initializes all Spring beans, including the auto-configured `OpenAiChatModel` from Spring AI's starter."

### `ResumeController`
- **Purpose**: Exposes the two REST endpoints; currently holds all business logic (there is no separate service layer).
- **Responsibilities**:
  - Parses uploaded files to text using Apache Tika.
  - Builds prompt strings for the two use cases (general analysis, ATS check).
  - Calls the AI model through Spring AI's `ChatClient`.
  - Wraps and returns the AI's response as JSON.
- **Methods**:
  - `analyser(MultipartFile file)` → handles `/analyze`.
  - `analyzeATS(MultipartFile file, String jobDescription)` → handles `/ats-check`.
- **Dependencies**: `ChatClient` (built from injected `OpenAiChatModel`), a local `Tika` instance.
- **Interview explanation**: "`ResumeController` is a `@RestController` mapped to `/api/resume`. It takes the injected `OpenAiChatModel` bean in its constructor and wraps it in a `ChatClient` using the fluent builder API. Each endpoint follows the same pattern: extract text with Tika, build a strict-JSON prompt using a Java text block, call the model, and return the raw content wrapped in a `Map`. Note: `@CrossOrigin("*")` allows requests from any origin, and there is currently no validation, service layer, or persistence — everything lives in this one controller, which would be a natural first refactor target (extracting a service layer)."

> **Note on an unused import**: `ResumeController.java` imports `org.apache.poi.ss.formula.functions.T` (an unrelated Apache POI internal class) but this import is not actually used anywhere in the class — it appears to be a leftover/accidental import.

---

## 🔧 Configuration

### `application.properties` (full contents)
```properties
spring.application.name=ResumeAnalyser

# Set the maximum size for a single file (e.g., 10MB)
spring.servlet.multipart.max-file-size=10MB

# Set the maximum size for the entire request (including all files) (e.g., 15MB)
spring.servlet.multipart.max-request-size=15MB

spring.ai.openai.api-key=${OPEN_API_KEY}
```

| Property | Purpose |
|---|---|
| `spring.application.name` | Names the application (shows in logs, Actuator if added later). |
| `spring.servlet.multipart.max-file-size` | Caps a single uploaded file at 10 MB. |
| `spring.servlet.multipart.max-request-size` | Caps the entire multipart request at 15 MB. |
| `spring.ai.openai.api-key` | Binds to environment variable `OPEN_API_KEY` — the OpenAI API key is never hardcoded in the file. |

### `pom.xml`
- Parent: `spring-boot-starter-parent` version `3.5.6`.
- Java version: `21`.
- Spring AI BOM version managed via `<spring-ai.version>1.0.3</spring-ai.version>` in a `dependencyManagement` import.
- Dependencies: `spring-boot-starter-web`, `spring-ai-starter-model-openai`, `tika-core`, `tika-parsers-standard-package` (both `2.9.2`), and `spring-boot-starter-test` (test scope).
- Build plugin: `spring-boot-maven-plugin` (enables `mvn spring-boot:run` and executable JAR packaging).

### Environment Variables
| Variable | Required | Purpose |
|---|---|---|
| `OPEN_API_KEY` | Yes | OpenAI API key, injected into `spring.ai.openai.api-key`. |

### Docker / docker-compose
**Not present** — no `Dockerfile` or `docker-compose.yml` exists in this repository.

---

## 🔌 External Integrations

### OpenAI (via Spring AI)
- **Purpose**: Generates the actual resume analysis and ATS scoring content.
- **Configuration**: `spring.ai.openai.api-key=${OPEN_API_KEY}` in `application.properties`; model auto-configured by `spring-ai-starter-model-openai`.
- **Authentication**: API key-based, read from the `OPEN_API_KEY` environment variable at runtime — never hardcoded.
- **Data flow**: Extracted resume text (and job description, for the ATS endpoint) → formatted into a prompt → sent via `ChatClient.prompt().user(prompt).call().content()` → OpenAI's Chat Completions API → text response returned to the controller.
- **Error handling**: None explicit — if the OpenAI call fails (bad key, rate limit, network error), the exception propagates up and results in Spring Boot's default error response, since no `try/catch` or `@ExceptionHandler` wraps the call.
- **Example**: See [API Documentation](#-api-documentation) cURL examples above.

### Apache Tika (local library, not a network integration)
- **Purpose**: Extracts plain text from uploaded resume files regardless of format.
- **Configuration**: No special configuration — a plain `new Tika()` instance is created directly in `ResumeController`.
- **Data flow**: `MultipartFile.getInputStream()` → `Tika.parseToString(InputStream)` → plain text string used in the AI prompt.
- **Error handling**: None explicit — parsing failures propagate as unhandled exceptions.

> **Not present**: Redis, Kafka, SMTP, Cloudinary, Swagger/OpenAPI, Google Drive, JWT — none of these appear anywhere in `pom.xml` or the source code.

---

## 🚀 Installation Guide

### Prerequisites
- **Java 21+** — [Adoptium Temurin](https://adoptium.net/)
- **Maven 3.8+** (or use the included `mvnw` wrapper — no separate install needed)
- **Git**
- **An OpenAI API key** — [platform.openai.com](https://platform.openai.com/api-keys)

> No database or Docker installation is required — this project has neither.

### Step-by-Step

**1. Clone the repository**
```bash
git clone https://github.com/mohitpawar61/ResumeAnalyser.git
cd ResumeAnalyser
```

**2. Set your OpenAI API key as an environment variable**

Linux/macOS:
```bash
export OPEN_API_KEY=sk-your-openai-api-key-here
```
Windows PowerShell:
```powershell
$env:OPEN_API_KEY="sk-your-openai-api-key-here"
```
Windows CMD:
```cmd
set OPEN_API_KEY=sk-your-openai-api-key-here
```

> ⚠️ Never commit your real API key to `application.properties` or version control.

**3. Build the project**
```bash
./mvnw clean install       # macOS/Linux
mvnw.cmd clean install     # Windows
```

**4. Run the application**
```bash
./mvnw spring-boot:run
```
Or run the packaged JAR:
```bash
./mvnw clean package
java -jar target/ResumeAnalyser-0.0.1-SNAPSHOT.jar
```

**5. Verify it's running**

The app starts on `http://localhost:8080` by default. Test with cURL or Postman using the endpoints documented in [API Documentation](#-api-documentation).

> There is no Swagger UI configured in this project, so there is no `/swagger-ui.html` to browse — use Postman or cURL to verify the APIs.

---

## 🐳 Docker

**Not present in current version.** No `Dockerfile` or `docker-compose.yml` exists in the repository, so there is nothing to document for build/run/networks/volumes/ports at this time. This is listed as a suggested addition under [Future Improvements](#-future-improvements).

---

## 🚢 Deployment

Currently, the only documented deployment path is running the built JAR directly on a host with Java 21 installed (`java -jar target/ResumeAnalyser-0.0.1-SNAPSHOT.jar`), with `OPEN_API_KEY` supplied as an environment variable at runtime. There is no CI/CD pipeline, no cloud deployment config (e.g., no `Procfile`, no Kubernetes manifests, no Elastic Beanstalk config), and no containerization present in the repository.

**Production considerations for a project at this stage:**
- Add rate limiting before exposing this publicly, since it directly proxies to a paid OpenAI API key with no throttling.
- Restrict `@CrossOrigin("*")` to specific known origins in production.
- Wrap AI/Tika calls in proper exception handling before deploying, to avoid leaking stack traces via Spring Boot's default error page.

---

## 🧪 Testing

The repository contains one test class: `ResumeAnalyserApplicationTests`, with a single `@Test` method `contextLoads()` — a standard Spring Boot smoke test that verifies the application context starts successfully. It does not assert any business logic, does not use Mockito for mocking, and there are no controller-level (`@WebMvcTest`) or integration tests for the two API endpoints.

**Manual testing** is done via Postman or cURL, as shown in [API Documentation](#-api-documentation). There is no Swagger UI in this project to test through a browser.

---

## ✅ Validation

There is **no explicit input validation** in this codebase — no `@Valid`, no Bean Validation annotations, no custom validators, and no manual null/empty checks on the `file` or `jd` parameters. The only enforced limits are Spring Boot's built-in multipart size caps (`10MB`/`15MB`) configured in `application.properties`. This is called out as a gap under [Future Improvements](#-future-improvements).

---

## ⚠️ Exception Handling

There is **no global exception handler** (`@ControllerAdvice`/`@ExceptionHandler`) and no custom exception classes anywhere in the codebase. Both controller methods declare `throws Exception`, meaning any failure (Tika parsing errors, OpenAI API errors, malformed multipart requests) propagates directly to Spring Boot's default error-handling mechanism, which returns a generic error JSON body (typically with status `500`) rather than a friendly, structured error response.

---

## 📝 Logging

There is **no custom logging configuration** in this project — no `logback-spring.xml`, no `Logger` usage in the source code, and no custom log levels set in `application.properties`. The application relies entirely on Spring Boot's default console logging (via Logback, Spring Boot's default logging framework) for framework-level startup/request logs.

---

## 🔒 Security (Framework-Level Notes)

As noted in [Authentication & Security](#-authentication--security), there is no Spring Security dependency in this project, meaning: no JWT, no BCrypt password hashing, no login/authorization checks, no CSRF protection (not applicable without sessions/forms), and no explicit SQL-injection protection (moot, since there is no database or SQL in the project). CORS is fully open (`@CrossOrigin("*")`). The one meaningful security practice actually present is that the **OpenAI API key is never hardcoded** — it's injected from the `OPEN_API_KEY` environment variable.

---

## 🗃 SQL

**Not applicable.** This project has no database, no JPA/Hibernate, and no SQL of any kind (no `schema.sql`, `data.sql`, or JPA repository queries).

---

## ⚡ Performance

There is no caching, pagination, transaction management, or connection pooling in this project — there's nothing to cache or paginate since there's no database, and no transactional boundaries since there's no persistence layer. The main performance-relevant factor is the latency of the outbound call to the OpenAI API, which is not configured with any timeout, retry, or circuit-breaker logic in the current code.

---

## 🧗 Challenges

Based on what the code reveals about the design choices made:

- **Getting the AI to return valid, parseable JSON reliably.** This is addressed through prompt engineering — the prompt explicitly instructs the model to "Return ONLY valid JSON," "Do not return markdown," and "Do not use \`\`\`json," and provides an example of the exact expected shape. This is a common, practical technique for constraining LLM output without a strict output-parsing library.
- **Supporting arbitrary resume file formats** (PDF, DOCX, TXT, etc.) without writing format-specific parsers. Solved by delegating entirely to Apache Tika's auto-detection and extraction, rather than hand-rolling parsers per file type.

---

## 🛣 Future Improvements

| Priority | Improvement |
|---|---|
| High | Extract a service layer — move Tika parsing and AI-calling logic out of `ResumeController` into a dedicated `ResumeService`. |
| High | Deserialize the AI's JSON response into typed DTOs instead of returning it as a raw JSON string inside a `Map`. |
| High | Add a global exception handler (`@ControllerAdvice`) with meaningful HTTP status codes and error messages. |
| High | Add input validation (file type checks, non-empty `jd`, file-not-null checks) before invoking Tika/AI calls. |
| Medium | Add Spring Security + JWT if user accounts are introduced. |
| Medium | Add a database (e.g., PostgreSQL + Spring Data JPA) to persist analysis history per user. |
| Medium | Add Swagger/OpenAPI docs (`springdoc-openapi-starter-webmvc-ui`) for interactive API exploration. |
| Medium | Add a `Dockerfile` and `docker-compose.yml` for containerized deployment. |
| Medium | Add rate limiting to protect the OpenAI API key from abuse/cost overrun. |
| Low | Add streaming responses (`Flux<String>`) for real-time token delivery to the client. |
| Low | Remove the unused `org.apache.poi.ss.formula.functions.T` import in `ResumeController`. |
| Low | Add unit/integration tests (`@WebMvcTest` with mocked `ChatClient`) for both endpoints. |

---

## 🩹 Troubleshooting

| Problem | Why It Happens | Solution |
|---|---|---|
| `500 Internal Server Error` on any request | No global exception handler exists, so any failure (bad file, AI call failure) surfaces as a generic error. | Check server console logs for the underlying stack trace — it will point to the actual failure (e.g., Tika parse error, OpenAI auth error). |
| `401 Unauthorized` from OpenAI (visible in logs) | `OPEN_API_KEY` environment variable not set or invalid. | Confirm the variable is exported in your shell/session before running `mvnw spring-boot:run`. |
| `413 Payload Too Large` | File exceeds the 10MB per-file or 15MB total request limits. | Increase `spring.servlet.multipart.max-file-size` / `max-request-size` in `application.properties`, or use a smaller file. |
| AI response isn't valid JSON on the client side | The client is trying to use `data.analysis` directly instead of `JSON.parse(data.analysis)`. | Remember the response wraps the AI's JSON as a **string**, not a nested object — parse it explicitly. |
| App won't start / bean creation error | `OpenAiChatModel` bean fails to auto-configure because no API key is bound. | Ensure `OPEN_API_KEY` is set before starting the app. |

---

## 🎤 Interview Preparation

**Q1: Walk me through what happens when a user calls `/api/resume/analyze`.**
> A: The client sends a multipart POST with a file. Spring MVC routes it to `ResumeController#analyser`, which uses `Tika.parseToString()` to extract plain text from the file regardless of its format. That text is injected into a strict-JSON prompt template using a Java text block, and passed to `chatClient.prompt().user(prompt).call().content()`, which calls OpenAI through Spring AI. The AI's raw text response (expected to be JSON) is wrapped in a `Map` under the key `"analysis"` and returned to the client as the HTTP response body.

**Q2: Why did you choose Apache Tika instead of writing your own PDF/DOCX parsers?**
> A: Tika detects file format from content (magic bytes), not file extension, and supports over a thousand formats through one unified API — `parseToString(InputStream)`. Writing separate parsers per format (PDFBox for PDF, docx4j for Word, etc.) would multiply the code and maintenance burden for no real benefit here.

**Follow-up: What are the tradeoffs of using Tika?**
> A: It's a heavier dependency than a single-format parser, and for very large or complex documents, extraction quality/formatting fidelity can vary. For this use case (extracting readable resume text for an LLM prompt), those tradeoffs are acceptable.

**Q3: How do you ensure the AI returns valid JSON, since LLMs are non-deterministic?**
> A: Through prompt engineering — the prompt explicitly says "Return ONLY valid JSON," bans markdown code fences, defines the exact expected keys and types, and gives a worked example. This project does not currently validate/parse the AI's output server-side before returning it, so if the model deviates from instructions, that's a current gap (documented under Future Improvements) — it would be more robust to attempt server-side JSON parsing with a fallback/retry.

**Q4: Why is there no database in this project?**
> A: The project is intentionally stateless — each analysis request is self-contained, and nothing needs to be remembered between calls for the current feature set. If features like "analysis history" or "user accounts" were added, a database would become necessary.

**Q5: What would you change if this had to go to production?**
> A: Add a service layer to separate business logic from the controller, add a global exception handler, add input validation, restrict CORS to known origins, add rate limiting to protect the OpenAI API budget, and add Swagger docs and tests.

**Follow-up: How would you protect the OpenAI API key/budget from abuse?**
> A: Add authentication so only known clients can call the endpoints, plus rate limiting (e.g., Bucket4j or a gateway-level limiter) to cap requests per user/IP.

---

## 🗒 Developer Notes (For Future You)

**How the project works, in one paragraph:** This is a two-endpoint Spring Boot API. Both endpoints live in one controller (`ResumeController`). Each endpoint does the same three things: (1) turn an uploaded file into plain text with Tika, (2) build a prompt that tells the AI exactly what JSON shape to return, (3) call OpenAI through Spring AI's `ChatClient` and hand back whatever text it returns, wrapped in a `Map`.

**Business flow:** User uploads resume → (optionally) provides a job description → gets back AI-generated structured feedback. No accounts, no history, no persistence.

**Important classes:** `ResumeController` is the *only* class with logic. `ResumeAnalyserApplication` is just the boot entry point.

**Important APIs:** `/api/resume/analyze` (general feedback) and `/api/resume/ats-check` (job-description-specific scoring).

**Important SQL:** None exists — don't go looking for a schema.

**Things to remember:**
- The API key comes from `OPEN_API_KEY`, not from a hardcoded value.
- The AI's response is returned as a **JSON string inside a JSON object** — always double-parse on the client.
- There's no validation — a missing `file` param or malformed multipart request will produce an unhandled exception, not a friendly error.

**Common mistakes:**
- Forgetting to set `OPEN_API_KEY` before running — the app will fail to configure the `OpenAiChatModel` bean.
- Assuming `data.analysis` is already an object on the client side — it's a string that needs `JSON.parse()`.

**Best interview explanation:** See [Project Explanation](#-project-explanation-interview-answer) below for the full narrative version.

---

## ⏱ Quick Revision

### 2-Minute Revision
Spring Boot API, Java 21. Two endpoints: resume analysis and ATS check. Apache Tika extracts text from any file format. Spring AI's `ChatClient` sends a strict-JSON prompt to OpenAI and returns the AI's text response. No database, no security, no Docker — stateless and minimal by design.

### 5-Minute Revision
Everything above, plus: the whole app is one controller class (`ResumeController`) and one boot class (`ResumeAnalyserApplication`) — no service/repository/DTO layers exist yet. Configuration lives in `application.properties`: app name, multipart size limits (10MB/15MB), and the OpenAI key bound from the `OPEN_API_KEY` env var. Both endpoints follow the identical pattern: Tika parse → build prompt via Java text block → `chatClient.prompt().user(prompt).call().content()` → wrap result in a `Map` → return as JSON. There's no exception handling, so failures bubble up as Spring Boot's default error response. There's no validation beyond Spring's built-in file-size caps.

### 10-Minute Revision
All of the above, plus the exact prompt contracts: `/analyze` expects the AI to return `keySkills` (array), `resumeQuality` (1–10), exactly 3 `improvements`, and a `summary`. `/ats-check` expects `atsScore` (0–100), `matchedKeywords`, `missingKeywords`, and a `summary`, comparing resume text against a pasted job description string. Dependency stack: `spring-boot-starter-web`, `spring-ai-starter-model-openai` (managed via the Spring AI BOM, version 1.0.3), `tika-core`/`tika-parsers-standard-package` (2.9.2), and `spring-boot-starter-test`. Only one real test exists (`contextLoads`). Known gaps to be ready to discuss: no service layer, no DTOs, no validation, no exception handling, no security, no database, no Docker, no Swagger, and one unused/leftover import (`org.apache.poi.ss.formula.functions.T`) in `ResumeController`.

---

## 🎙 Project Explanation (Interview Answer)

*An 8–10 minute natural spoken explanation of this project, start to finish:*

"So this project is called Resume Analyser — it's a Spring Boot REST API I built to give job seekers instant AI feedback on their resumes. The core idea is simple: a user uploads their resume file, and within a couple of seconds they get back a structured analysis — their key skills, a quality score out of ten, three concrete improvement suggestions, and a short summary — generated by an AI model.

I built it on Java 21 and Spring Boot 3.5.6, using Spring AI as the integration layer to talk to OpenAI. One of the design decisions I'm proudest of is how I handle file uploads — resumes come in all kinds of formats: PDF, Word docs, plain text, sometimes even scanned images. Rather than writing separate parsing logic for each format, I used Apache Tika, which is a document-parsing library that auto-detects the file type from its actual content — not just the file extension — and extracts the text in one call. So from the API's point of view, it doesn't matter what format the resume is in; Tika normalizes it all down to plain text.

Once I have that plain text, I build a prompt for the AI model. This is where prompt engineering came in — I needed the AI's response to be reliably structured, because downstream I'm treating it as JSON. So the prompt is very explicit: it tells the model to return only valid JSON, not to wrap it in markdown code fences, defines the exact keys and types I expect, and even gives a worked example of the output shape. That prompt gets sent through Spring AI's `ChatClient`, which is really nice because it collapses what would normally be a lot of boilerplate — building the HTTP request, handling authentication headers, serializing and deserializing the OpenAI API's response format — into basically one fluent call: `chatClient.prompt().user(prompt).call().content()`.

The project actually has two endpoints that both follow this exact same pattern. The first is `/api/resume/analyze`, which just gives a general critique of the resume on its own. The second is `/api/resume/ats-check`, which is more targeted — the user also pastes in a job description, and the AI compares the resume against that specific posting the way an actual Applicant Tracking System would, and returns a match score along with which keywords matched and which are missing. That second endpoint is honestly the more business-valuable one, because it lets a user tailor their resume before they apply to a specific job, rather than getting generic feedback.

In terms of configuration, I made sure the OpenAI API key is never hardcoded — it's read from an environment variable, `OPEN_API_KEY`, and injected through `application.properties` using Spring's property placeholder syntax. I also set sensible file-size limits — ten megabytes per file, fifteen for the whole request — just as a basic safeguard against oversized uploads.

Now, I'll be upfront about where the project currently stands architecturally, because I think it's important to be honest about it in an interview: right now, all the logic lives in a single controller class. There's no separate service layer, no DTOs, no database, and no security. It's intentionally stateless — nothing is saved between requests. If I were to take this further toward production, my next steps would be: pulling the Tika and AI-calling logic out into a proper service layer so the controller is just responsible for routing; adding a global exception handler, because right now any failure just bubbles up as Spring Boot's generic error response; adding input validation; and probably adding a database if I wanted to support saving analysis history per user, which would also mean introducing authentication.

So overall, this project demonstrates end-to-end integration of a modern Java backend with an LLM provider — from raw file upload, through format-agnostic parsing, through carefully engineered prompts, to a clean JSON API response — and I can speak clearly to both what's implemented and what the natural next iteration would look like."

---

## 🤝 Contributing

This is currently a personal/portfolio project. If you'd like to contribute, feel free to fork the repository, make your changes on a feature branch, and open a pull request describing what you changed and why.

---

## 📄 License

 MIT License

Copyright (c) 2026 Mohit Pawar

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

---

## 📬 Contact

**Mohit Pawar**
GitHub: [@mohitpawar61](https://github.com/mohitpawar61)
Repository: [github.com/mohitpawar61/ResumeAnalyser](https://github.com/mohitpawar61/ResumeAnalyser)
