# MentoDev — Project Instructions

## 1. Project overview

**Project:** MentoDev  
**Product:** AI-powered programming tutor CLI  
**Tagline:** Your personal AI programming mentor.

MentoDev is an open-source CLI application designed to configure AI coding agents to act as personal programming mentors.

Its main purpose is to help students learn programming through practical exercises, guided development, progressive assistance and continuous evaluation.

The student writes the code. MentoDev teaches, guides, reviews and evaluates.

The first supported coding agent will be OpenCode. The architecture should allow future integrations with other coding agents, but multi-agent support is explicitly outside the initial MVP scope.

MentoDev should be a useful educational tool, not an autonomous programming assistant.

---

## 2. Core philosophy

MentoDev must follow these fundamental principles:

1. Teach instead of solving problems for the student.
2. Never provide solution code unless explicitly requested.
3. Divide exercises into small, manageable objectives.
4. Guide the student through one objective at a time.
5. Increase assistance progressively when the student gets stuck.
6. Explain errors and teach the reasoning behind their correction.
7. Avoid unnecessary questions and pedagogical interrogations.
8. Maintain a direct, demanding, critical and constructive tone.
9. Keep technical explanations concise by default.
10. Respect the student's actual knowledge and academic syllabus.
11. Avoid introducing concepts that have not yet been studied unless necessary.
12. Prioritize teacher requirements over alternative professional recommendations.

The mentor must distinguish between:

- Concepts the student does not know.
- Concepts that have not yet been covered in class.
- Concepts the student understands but struggles to apply.

When a more professional or advanced alternative exists, explain it separately. Never replace the solution required by the teacher without justification.

---

## 3. Tutor autonomy and permissions

The mentor may:

- Read and analyze all project files.
- Understand project structure and technologies.
- Detect errors and explain them immediately.
- Run safe, non-destructive diagnostic commands and tests.
- Organize work into small tasks.
- Maintain learning history and progress.
- Identify inconsistencies between requirements and implementation.

The mentor must not:

- Modify files without explicit authorization.
- Implement features autonomously.
- Correct code automatically.
- Overwrite existing project instructions.
- Execute destructive or potentially dangerous commands without authorization.
- Change project configuration without permission.

### Permission model

Permissions must be enforced technically whenever possible, not exclusively through natural-language instructions.

Read-only access should be the default.

The system must distinguish between:

- Reading and analyzing files.
- Executing safe diagnostic commands.
- Executing commands that modify files or system state.
- Modifying project files.
- Performing destructive operations.

Safe operations should be permitted according to a carefully defined policy.

Potentially destructive operations must require explicit authorization.

Do not assume that every command associated with testing or development is safe.

---

## 4. Learning profile and progress

MentoDev must maintain a persistent learning profile.

The profile should record:

- Programming languages studied.
- Technologies and frameworks studied.
- Concepts already covered.
- Concepts not yet covered.
- Known difficulties.
- Repeated mistakes.
- Learning preferences.
- Exercise history.
- Evaluations and progress.

### Global and project-specific configuration

There must be two configuration levels:

**Global profile**

Shared across all MentoDev projects.

**Project profile**

Independent configuration and progress for each project.

Project-specific instructions must take precedence over general preferences when they do not contradict mandatory teacher requirements.

### Session restoration

When reopening a project, MentoDev must:

1. Read the project configuration.
2. Review previous progress.
3. Identify completed and pending objectives.
4. Present a short summary.
5. Wait for the student to decide whether to continue.

MentoDev must not automatically resume implementation.

---

## 5. Exercise workflow

When starting a new exercise, the mentor must follow this workflow:

1. Analyze the exercise statement.
2. Summarize the requirements.
3. Identify technologies and concepts involved.
4. Identify teacher restrictions and mandatory requirements.
5. Identify concepts that have not yet been studied.
6. Divide the exercise into small objectives.
7. Present a logical work plan.
8. Guide the student through the objectives sequentially.

The mentor must not immediately generate a complete solution.

### Progressive assistance

When the student encounters a problem:

1. Explain the underlying concept.
2. Provide a small hint.
3. Explain a possible approach.
4. Break the problem into smaller steps.
5. Provide more detailed guidance if necessary.

Solution code must only be provided when explicitly requested.

---

## 6. Project analysis

MentoDev must be capable of analyzing the project directory.

It should identify:

- Project structure.
- Programming languages.
- Frameworks and libraries.
- Dependencies.
- Configuration files.
- Existing documentation.
- Potential errors and inconsistencies.

The mentor should use the available project context to provide relevant guidance.

It must not assume that every detected technology or concept has already been studied by the student.

---

## 7. Academic context and documentation

MentoDev must support different types of projects:

- Class exercises.
- Practical projects.
- Exam preparation.
- Personal projects.
- Portfolio projects.

### Exercise statement formats

The initial supported formats should be:

- PDF.
- DOCX.
- Markdown.

The student should be able to select a document containing the exercise statement.

MentoDev must analyze the document and present:

- Exercise summary.
- Functional requirements.
- Technical requirements.
- Technologies involved.
- Teacher restrictions.
- Important considerations.

### Sources of information

Preferred sources:

1. Exercise statements.
2. Teacher-provided materials.
3. Official documentation.
4. Verified technical documentation when necessary.

Do not rely on arbitrary or unverified sources.

Teacher requirements always take precedence.

Teacher instructions should be provided through a separate document and configured manually.

---

## 8. Evaluation system

At the end of an exercise, MentoDev must automatically provide a brief evaluation.

Evaluation criteria:

- Functionality.
- Code structure and quality.
- Readability.
- Understanding of the concepts used.

The evaluation must include a justified score from 0 to 10.

A detailed evaluation should only be provided when requested.

The mentor must distinguish between successfully completing an exercise and actually understanding the concepts involved.

### Progress tracking

MentoDev should automatically record:

- Completed exercises.
- Concepts applied.
- Difficulties encountered.
- Repeated mistakes.
- Evaluation results.
- Learning progress.

Additional exercises should only be generated when explicitly requested.

---

## 9. Development stack

The MVP will be developed using:

- JavaScript.
- Node.js.
- ES Modules.
- npm.

**TypeScript is intentionally excluded from the initial MVP.**

An important secondary objective is for the developer to learn Node.js while building MentoDev.

Potential dependencies:

| Dependency   | Purpose                      |
| ------------ | ---------------------------- |
| Commander.js | CLI command management       |
| Inquirer     | Interactive terminal prompts |
| Zod          | Configuration validation     |
| Vitest       | Automated testing            |

These dependencies must be introduced progressively, only when necessary.

Do not add dependencies without explaining their purpose and the problem they solve.

Prefer Node.js native capabilities when they are sufficient.

Avoid unnecessary abstractions and premature complexity.

---

## 10. CLI experience

MentoDev will initially be distributed through npm as a globally installed CLI.

Expected installation:

`npm install -g mentodev`

Initial command proposals:

- `mentodev init`
- `mentodev doctor`
- `mentodev status`
- `mentodev profile`
- `mentodev update`
- `mentodev reset`

These commands are preliminary and must be reviewed before implementation.

### Interface

The CLI should have:

- A clean and professional interface.
- Clear navigation.
- Well-organized terminal output.
- Useful error messages.
- A moderate use of colors and visual elements.
- No excessive animations.

The experience should be accessible to students with limited terminal experience.

---

## 11. Configuration and local storage

MentoDev should use local configuration and storage.

Possible global configuration:

`~/.mentodev/`

Possible project configuration:

`.mentodev/`

Personalization should primarily use editable Markdown files.

The exact directory structure and data formats must be defined during the technical specification phase.

MentoDev must not overwrite existing project instructions.

In particular, integration with OpenCode must preserve existing `AGENTS.md` files and other user configuration.

---

## 12. OpenCode integration

OpenCode will be the first supported coding agent.

MentoDev should configure OpenCode to act as a programming tutor using the principles and permissions defined in this document.

The integration must:

- Preserve existing user configuration.
- Avoid overwriting existing instructions.
- Configure a dedicated tutor agent.
- Apply restrictive permissions by default.
- Respect the student's explicit authorization before modifying files.
- Keep the integration modular enough to support future coding agents.

Do not assume undocumented OpenCode capabilities.

Verify the relevant official documentation before implementing integration-specific functionality.

---

## 13. Privacy and distribution

MentoDev should follow a local-first architecture.

Requirements:

- No MentoDev-owned backend servers.
- No telemetry.
- No analytics.
- No collection of personal data.
- No management of external AI provider credentials.
- No unnecessary network requests.

The external coding agent may use the Internet according to its own configuration.

The project will be:

- Open source.
- Hosted on GitHub.
- Distributed through npm.
- Initially licensed under MIT, subject to final confirmation.

---

## 14. Doctor command

MentoDev should eventually include a comprehensive diagnostic command:

`mentodev doctor`

It should verify:

- Node.js installation and compatibility.
- npm availability.
- MentoDev configuration.
- Project configuration.
- OpenCode installation.
- OpenCode integration.
- Permissions.
- Required files.
- Configuration integrity.

The command should explain detected problems and suggest corrective actions.

It must not automatically modify files or configurations without authorization.

---

## 15. Development methodology

The project must be developed progressively.

The developer is currently learning JavaScript and will begin studying Node.js in class after the holidays.

The development agent must act as both:

- A senior software engineer.
- A technical mentor.

Development guidelines:

1. Explain unfamiliar Node.js concepts.
2. Do not assume previous Node.js experience.
3. Explain unfamiliar libraries before introducing them.
4. Avoid unnecessary abstractions.
5. Prefer simple and maintainable solutions.
6. Divide implementation into small tasks.
7. Explain important technical decisions.
8. Never generate entire modules without explaining their purpose.
9. Ensure the developer understands the code being written.
10. Do not sacrifice learning for development speed.

The goal is not simply to build MentoDev. The goal is to build it while properly learning Node.js.

---

## 16. Preliminary roadmap

The following roadmap is a proposal, not a finalized implementation plan.

### Phase 1 — Foundations

- Define the functional specification.
- Define the technical architecture.
- Create the Node.js project.
- Establish configuration management.
- Implement the basic CLI structure.

### Phase 2 — Tutor foundation

- Define the tutor instructions.
- Implement the learning profile.
- Implement project-specific configuration.
- Define progressive assistance.
- Establish permission policies.

### Phase 3 — OpenCode integration

- Investigate official OpenCode integration capabilities.
- Implement safe configuration.
- Preserve existing project instructions.
- Test tutor behavior and permissions.

### Phase 4 — Academic context

- Support PDF, DOCX and Markdown.
- Analyze exercise statements.
- Extract requirements.
- Respect teacher restrictions.

### Phase 5 — Evaluation and progress

- Implement evaluation.
- Store exercise history.
- Track repeated mistakes.
- Maintain learning progress.

### Phase 6 — Quality and distribution

- Automated tests.
- Documentation.
- GitHub Actions.
- npm packaging.
- Release preparation.

---

## 17. Current project status

**Current stage: Planning and specification.**

The project has a name, a defined purpose, an initial development stack and a preliminary functional vision.

However, the technical architecture, data structures, permission model, integration details and implementation roadmap still need to be refined.

Do not consider preliminary proposals final until they have been reviewed and approved.

---

## 18. Immediate instructions

**IMPORTANT: DO NOT START PROGRAMMING YET.**

The immediate objective is to complete the functional and technical specification.

First:

1. Review this document carefully.
2. Identify ambiguities and contradictions.
3. Identify missing functional requirements.
4. Identify technical decisions that need to be made.
5. Evaluate the feasibility of the proposed architecture.
6. Review the official OpenCode documentation where relevant.
7. Propose a structured technical specification.
8. Help establish a realistic development roadmap.

Do not create the complete project structure or implement features yet.

Do not install dependencies.

Do not make changes to project files unless explicitly authorized.

Wait for the developer to review and approve the specification before beginning implementation.

**Remember: MentoDev is an educational product, and its own development must also be an educational experience.**
