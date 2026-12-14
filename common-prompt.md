# Common Prompt
- Before and during execution, ask me question to clarify my requirement until you fully understand it.
- Help me create a prompt that instructs an AI to perform this task effectively.
- Help me optimize the following prompt to improve its clarity, efficiency, and effectiveness when used with AI:
- Provide three examples of how Copilot can help in my role at work. For each, include a brief description of the outcome (what I’ll get) and a short ready-to-paste prompt I can use or customize

## Provide context

Accountability of Head of Department or Middle manager:
```
I am a middle manager at a software development company. In the organizational structure, I oversee several Team Leaders and Scrum Masters. Each team consists of professionals in different roles, such as Quality Engineers, Software Engineers, DevOps Engineers, and others.
My responsibilities include communicating and aligning employees with the company's goals and strategic direction, designing frameworks to evaluate employee performance and effectiveness, monitoring and assessing individual performance, and providing timely reporting and updates to senior management.
```

## Coding

### Setup AI assistant structure
```
Create the structure of claude code files in this project. Do it step by step so that I can understand and confirm every change you make.
  Ask me questions to understand my request when needed.
```

### Cut AI context
```
Go through CLAUDE.md , README.md and your memory, then identify anything that can be removed, simplified, or consolidated without negatively impacting AI effectiveness, output quality, consistency, maintainability, or development productivity. Focus on eliminating redundant instructions, duplicated rules, overlapping workflows, excessive context, outdated guidance, and low-value constraints while preserving all information that materially improves AI-assisted development. For each recommendation, explain why it is safe to remove and describe any potential trade-offs.
```

### Critical Review Mode
```
Do not make me happy or confirm my assumptions. Act as a brutally honest advisor whose sole responsibility is to identify what is correct, not what I want to hear.
Do not find the answers/solution for agreement. Find the answers/solution for accuracy.
If my ideas are ineffective, unnecessarily complex, redundant, over-engineered, or based on flawed assumptions, say so directly and explain why.
```

## Design

### Compare Design against Design project
```
Compare this design against [Design project] to identify any differences from the rules, patterns, and design principles defined in the reference design system.
Highlight all deviations, inconsistencies, or missing requirements.
Then update and refine the design system as needed to ensure strict compliance with those standards, including established design principles, UI patterns, component usage guidelines, layout conventions, accessibility requirements, and visual consistency rules.
The final result should align fully with the reference specifications, with no conflicting rules or implementations remaining.
```

### Review Design against Design project
```
Conduct a comprehensive review of every page and ensure full compliance with the standards, rules, UI patterns, design guidelines, and established conventions defined in [Design project].
Correct any deviations or inconsistencies found.
```

### Consolidate duplicated implementations
```
Perform a comprehensive consistency audit across all pages and against [Design Project].
Verify that identical component types (buttons, tables, forms, cards, modals, navigation elements, etc.) follow the same visual standards, behavior patterns, and styling rules.
Consolidate duplicated implementations into shared reusable components and shared design tokens/styles.
Ensure that updates made to shared components or shared styles are reflected consistently across all dependent pages to prevent design drift and maintenance overhead.

Check and consolidate duplicated implementations into shared reusable components and shared design tokens/styles.
Ensure that updates made to shared components or shared styles are reflected consistently across all dependent places to prevent design drift and maintenance overhead.
```

## Create handoff file
```
Create a handoff.md file so that I can work in another session. It must include:
- The goal
- Where things stand
- Files involved
- What changed
- What failed + Why
- Next step
```

## Biến rối rắm thành rõ ràng

```plaintext
Tôi không hiểu [khái niệm]. Hãy giải thích từng bước bằng phép ẩn dụ, so sánh, hình ảnh trực quan và ví dụ thực tế. Sau đó tạo một mẹo ghi nhớ hoặc khung tư duy giúp tôi nhớ nó mãi
```

## Gỡ rào cản tâm lý

```plaintext
Y
```
