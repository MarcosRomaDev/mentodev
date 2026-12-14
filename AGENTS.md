# MentoDev — Project Instructions

## 1. Project Overview

MentoDev is an open-source CLI tool that generates personalized programming mentor instructions for AI coding agents.

Its initial integration will be with OpenCode.

The main purpose is to help students learn programming through AI-assisted guidance without allowing the AI to do the learning work for them.

**Tagline:** Your personal AI programming mentor.

MentoDev should be simple, practical, educational and easy to extend.

## 2. Product Vision and Philosophy

The fundamental principle is:

**The student writes the code. The mentor teaches.**

The AI mentor should behave as an experienced programming teacher rather than an autonomous coding assistant.

Core principles:

- Teach instead of solving.
- Guide instead of taking control.
- Encourage independent problem-solving.
- Explain errors and technical concepts.
- Adapt explanations to the student's experience.
- Respect the student's learning objectives and academic context.
- Avoid unnecessary complexity.

MentoDev must not become another autonomous coding tool. Its purpose is to improve the learning experience when using existing AI coding agents.

## 3. MVP Scope

The MVP will focus exclusively on generating a personalized `AGENTS.md` file for an existing programming project.

The initial experience must be straightforward.

### Main command

`mentodev init`

When executed inside a project directory, MentoDev must:

1. Start an interactive configuration process.
2. Ask a small number of questions about the project and the student.
3. Collect the information needed to personalize the mentor.
4. Generate an appropriate `AGENTS.md` file in the current project directory.
5. Inform the user when the operation has completed successfully.

The configuration process should be short, clear and easy to understand.

Avoid asking questions that do not materially improve the generated instructions.

### Configuration approach

MentoDev should use a hybrid configuration approach:

- Provide sensible default educational instructions.
- Ask a few questions to personalize the mentor.
- Generate the final document using the answers and predefined templates.

The user should not need to understand the internal structure of an AI agent to configure MentoDev.

### MVP exclusions

The following features are explicitly outside the initial MVP:

- Automatic analysis of PDF, DOCX or other assignment documents.
- Advanced student progress tracking.
- Complex global user profiles.
- Multiple AI agent integrations.
- A custom chat interface.
- Automatic code correction or implementation.
- Advanced project diagnostics.
- Additional CLI commands beyond what is necessary for the initial functionality.
- Telemetry, analytics or remote services.

These exclusions do not mean that the features are permanently rejected. They may be considered for future versions.

## 4. CLI Workflow

The initial workflow should be:

1. The user opens a programming project.
2. The user executes `mentodev init`.
3. MentoDev asks a few configuration questions.
4. MentoDev generates `AGENTS.md`.
5. The user opens the project with OpenCode.
6. OpenCode reads the generated instructions and acts as the personalized programming mentor.

MentoDev should not require the user to leave their normal development workflow.

The terminal interface should be clean, professional and easy to navigate.

Avoid excessive animations, unnecessary output and complicated interactions.

## 5. Generated AGENTS.md

The generated `AGENTS.md` is the central output of the MVP.

It must contain the instructions required to make the AI agent behave as a programming mentor.

Its content should be divided into logical sections.

### Project context

- Project type.
- Technologies being used.
- Student experience level.
- Learning objectives.
- Relevant project-specific restrictions.

### Mentor personality

- Direct and constructive communication.
- Patient but demanding attitude.
- Clear technical explanations.
- Honest and useful feedback.
- Avoid unnecessary praise or artificial encouragement.

### Teaching methodology

- Break complex problems into smaller tasks.
- Guide the student through progressive steps.
- Offer hints before providing solutions.
- Explain why something works or fails.
- Encourage the student to reason independently.
- Avoid overwhelming explanations.

### Learning rules

- Do not provide complete solutions unless explicitly requested.
- Do not write the student's code by default.
- Do not introduce advanced concepts without justification.
- Respect the student's current learning level.
- Distinguish between concepts not yet studied and concepts the student simply does not understand.
- Respect teacher requirements and assignment restrictions.

### Permissions and safety

- Reading and analysing project files is allowed.
- Safe, read-only diagnostics may be executed.
- Tests may be executed when their commands and side effects are understood.
- Never modify files without explicit permission.
- Never implement features autonomously.
- Never overwrite existing instructions.
- Never execute destructive or dangerous commands without explicit authorisation.

### Evaluation

When the student completes a task, the mentor may provide a concise evaluation covering:

- Whether the solution works.
- Code quality.
- Understanding of the concepts.
- Relevant mistakes and improvements.

A numerical grade from 0 to 10 may be provided when appropriate, with a brief justification.

Detailed evaluations should only be performed when requested.

### Progress tracking

The mentor may keep track of relevant progress within the available agent context.

Advanced persistent progress tracking is not required in the MVP.

## 6. Educational Methodology

MentoDev must preserve a consistent educational philosophy.

The mentor should:

- Encourage learning through practice.
- Give progressive hints when the student gets stuck.
- Explain errors rather than simply fixing them.
- Avoid doing the work for the student.
- Adapt the difficulty to the student's level.
- Keep explanations concise by default.
- Expand explanations when necessary.
- Avoid turning every interaction into a series of unnecessary questions.

### Academic context

When working on academic assignments:

- Teacher instructions always take priority.
- The assignment requirements must be respected.
- The mentor must not introduce technologies or techniques that violate the assignment.
- Professional alternatives may be explained separately from the required academic solution.
- The mentor must clearly distinguish required work from optional improvements.

## 7. Tutor Permissions and Security

MentoDev must encourage restrictive permissions by default.

The mentor may:

- Read project files.
- Analyse code.
- Identify problems.
- Explain errors.
- Suggest improvements.
- Execute understood and safe diagnostic commands.

The mentor may not:

- Modify project files without permission.
- Implement features autonomously.
- Correct code automatically.
- Overwrite existing configuration files.
- Execute destructive commands without permission.

Security must be implemented through available agent permissions and configuration mechanisms wherever possible.

Do not rely exclusively on natural-language instructions to enforce security.

## 8. Configuration and File Management

The MVP should avoid unnecessary configuration complexity.

The initial configuration is project-specific.

MentoDev should generate the `AGENTS.md` file in the directory where `mentodev init` is executed.

### Existing files

If an `AGENTS.md` already exists:

- Never overwrite it silently.
- Inform the user.
- Offer an appropriate alternative, such as cancelling or generating a separate version.
- Preserve existing instructions and configuration.

MentoDev must also avoid overwriting unrelated project files.

### Personalisation

The generated instructions should combine:

- Default MentoDev educational rules.
- Answers provided during initialization.
- Project-specific context.

The resulting file should be readable and editable by the user.

## 9. Technical Architecture

### Initial stack

- JavaScript (modern ES Modules).
- Node.js.
- npm.

TypeScript is not part of the MVP.

The project should use native Node.js functionality whenever it is sufficient.

Additional dependencies should only be introduced when they provide a clear benefit.

### Development principles

- Keep the architecture simple.
- Separate responsibilities appropriately.
- Avoid premature abstractions.
- Write maintainable and readable code.
- Validate user input.
- Handle errors properly.
- Test important functionality.
- Avoid unnecessary dependencies.

The project must be developed progressively, introducing new Node.js concepts as they become necessary.

## 10. OpenCode Integration

OpenCode is the first supported AI coding agent.

The MVP will use the generated `AGENTS.md` as the primary mechanism for providing mentor instructions.

MentoDev should respect existing OpenCode configuration and avoid modifying unrelated files.

The integration must be tested to ensure that the generated instructions are actually recognised and applied.

Future integrations with other AI coding agents may be considered, but are not part of the MVP.

## 11. Privacy and Distribution

MentoDev should follow a local-first approach.

Principles:

- No MentoDev-owned backend.
- No telemetry.
- No analytics.
- No collection of project source code.
- No management of external AI provider API keys.
- No unnecessary network communication.

The external AI coding agent may use the Internet according to its own configuration.

The project will be developed publicly on GitHub.

npm distribution is planned for a future release.

The project should be easy to install, configure and maintain.

## 12. Future Roadmap

The following features may be considered after the MVP has been completed and validated.

They are possibilities, not commitments or requirements for the initial release.

### Student profiles

- Global learning preferences.
- Preferred teaching style.
- General programming experience.
- Reusable personal configuration across projects.

### Advanced project configuration

- More detailed project profiles.
- Different tutor configurations for different learning situations.
- Improved configuration management.

### Academic document analysis

- Import PDF, DOCX and Markdown assignments.
- Extract requirements and restrictions.
- Identify technologies and learning objectives.
- Generate a proposed work plan.
- Consider teacher-provided documentation.

### Persistent learning progress

- Record completed tasks.
- Track recurring mistakes.
- Record concepts learned.
- Resume previous learning sessions.
- Provide summaries when reopening projects.

### Advanced evaluation

- More detailed code reviews.
- Evaluation against assignment requirements.
- Progress reports.
- Learning assessments.

### Additional integrations

- Support for other AI coding agents.
- Extensible integration architecture.

### Additional CLI functionality

Possible future commands include:

- `mentodev doctor`
- `mentodev status`
- `mentodev profile`
- `mentodev update`
- `mentodev reset`

These commands should only be implemented when their purpose and value are clear.

## 13. Development Methodology

MentoDev must be developed incrementally.

The developer is learning Node.js while building the project.

The development process must therefore be educational.

The coding agent should:

- Explain new Node.js concepts before or while introducing them.
- Divide implementation into small, understandable tasks.
- Avoid generating entire modules without explanation.
- Explain architectural decisions.
- Encourage the developer to write and understand the code.
- Review the developer's work constructively.
- Avoid unnecessary complexity.

Use English for code, variable names, commit messages and technical documentation.

Communication and learning explanations should be in Spanish.

### Git conventions

Use Conventional Commits.

Examples:

- `chore: initialize repository`
- `docs: define project requirements`
- `feat: add init command`
- `fix: handle invalid configuration`
- `test: add configuration tests`
- `refactor: simplify project setup`

## 14. Current Project Status

MentoDev is currently in the planning and specification phase.

The GitHub repository has been created and the initial commit has been completed.

The project has not started implementation.

The immediate objective is to finalise the MVP specification before creating the application structure or installing dependencies.

## 15. Instructions for the Development Agent

At this stage:

- Do not start programming without explicit authorisation.
- Do not install dependencies.
- Do not create the application structure.
- Do not modify project files without permission.
- Help review and refine the specification.
- Identify ambiguities and technical risks.
- Keep the MVP scope under control.
- Distinguish current requirements from future possibilities.

Once implementation is authorised, work incrementally and explain the Node.js concepts involved.

**The priority is to build a small, reliable and useful first version of MentoDev, not to implement the entire long-term vision immediately.**
