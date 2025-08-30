# Code Style Guide

## Context

Global code style rules for Agent OS projects.

<conditional-block context-check="general-formatting">
IF this General Formatting section already read in current context:
  SKIP: Re-reading this section
  NOTE: "Using General Formatting rules already in context"
ELSE:
  READ: The following formatting rules

## General Formatting

### Indentation
- Use tabs
- Maintain consistent indentation throughout files
- Align nested structures for readability

### Naming Conventions
- **Methods and Variables**: Use camel case (e.g., `userProfile`, `calculateTotal`)
- **Classes and Modules**: Use PascalCase (e.g., `UserProfile`, `PaymentProcessor`)
- **Constants**: Use UPPER_SNAKE_CASE (e.g., `MAX_RETRY_COUNT`)

### String Formatting
- Use single quotes for strings: `'Hello World'`
- Use double quotes only when interpolation is needed
- Use template literals for multi-line strings or complex interpolation

### Code Comments
- Add brief comments above non-obvious business logic
- Document complex algorithms or calculations
- Explain the "why" behind implementation choices
- Never remove existing comments unless removing the associated code
- Update comments when modifying code to maintain accuracy
- Keep comments concise and relevant
</conditional-block>

<conditional-block task-condition="scala-play" context-check="scala-play-style">
IF current task involves writing or updating Play Framework or Scala API code:
  IF scala-play-style.md already in context:
    SKIP: Re-reading this file
    NOTE: "Using Scala Play style guide already in context"
  ELSE:
    <context_fetcher_strategy>
      IF current agent is Claude Code AND context-fetcher agent exists:
        USE: @agent:context-fetcher
        REQUEST: "Get Scala Play rules from code-style/scala-play-style.md"
        PROCESS: Returned style rules
      ELSE:
        READ the following style guides (only if not already in context):
        - @.agent-os/standards/code-style/scala-play-style.md (if not in context)
    </context_fetcher_strategy>
ELSE:
  SKIP: Scala Play style guide not relevant to current task
</conditional-block>

<conditional-block task-condition="scala" context-check="scala-style">
IF current task involves writing or updating Scala code (general / services / business logic):
  IF scala-style.md already in context:
    SKIP: Re-reading this file
    NOTE: "Using Scala style guide already in context"
  ELSE:
    <context_fetcher_strategy>
      IF current agent is Claude Code AND context-fetcher agent exists:
        USE: @agent:context-fetcher
        REQUEST: "Get Scala style rules from code-style/scala-style.md"
        PROCESS: Returned style rules
      ELSE:
        READ: @.agent-os/standards/code-style/scala-style.md
    </context_fetcher_strategy>
ELSE:
  SKIP: Scala style guide not relevant to current task
</conditional-block>
