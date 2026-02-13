# Learnability-Integration-Ranker

A sophisticated ObjectiveAI Function that ranks software libraries by two deeply intertwined qualities: **learnability** (how easily developers can learn and adopt the library) and **ecosystem integration** (how cleanly the library integrates into the existing tech stack and architecture).

## Purpose

Choosing a library is one of the most consequential decisions a development team makes. The wrong choice fails slowly through mounting friction, abandoned adoption, and eventual rewrites. This function transforms library selection from a gut-driven decision into a structured, multidimensional evaluation.

## How It Works

The function evaluates each library across three complementary dimensions:

### 1. Learnability Dimensions
- **Documentation Quality**: Conceptual documentation, progressive disclosure, accuracy, example density, searchability
- **API Design Intuitiveness**: Naming conventions, predictability, principle of least surprise, surface area, conceptual weight
- **Mental Model Alignment**: Paradigm compatibility, abstraction level match, familiar patterns
- **Onboarding Gradient**: Time to first success, error recovery, incremental adoption capability
- **Community Learning Resources**: Tutorial availability, Stack Overflow presence, active community support

### 2. Ecosystem Integration Dimensions
- **Dependency Compatibility**: Version conflicts, transitive dependency count, platform alignment
- **Architecture & Pattern Compatibility**: State management alignment, data flow patterns, error handling conventions, async patterns
- **Build & Toolchain Integration**: Module format support, TypeScript definitions, tree-shaking, build configuration requirements
- **Interoperability**: Composition model, extension points, standard protocol adherence
- **Migration & Adoption Path**: Incremental adoption, escape hatches, backward compatibility
- **Ecosystem Maturity & Trajectory**: Maintenance health, adoption momentum, corporate/community backing

### 3. Holistic Assessment
- **Cumulative Friction**: Whether small frictions compound into adoption barriers
- **Joy of Use**: Whether the library is pleasant and rewarding to work with
- **Strategic Fit**: Alignment with project trajectory and long-term direction
- **Team-Specific Factors**: Match with team expertise, preferences, learning culture, risk tolerance
- **Learnability-Integration Synergy**: Whether the dimensions reinforce or contradict each other
- **Confidence in Evaluation**: Assessment quality based on information richness

## Input

```json
{
  "items": [
    "Library description 1",
    "Library description 2",
    ["Library description 3 part 1", "Library description 3 part 2"],
    ...
  ],
  "context": "Project context describing tech stack, team expertise, architectural patterns, timeline, risk tolerance, and other environmental factors"
}
```

**items**: Array of library descriptions (minimum 2). Each item can be text or composite arrays of text.

**context**: String describing the project environment. This is essential because learnability and integration are relative to a specific team and project context.

## Output

An array of scores [0-1] per library, forming a probability distribution where higher scores indicate superior learnability and integration fit for the given project context.

Example:
```json
[0.35, 0.65]  // Second library is more learnable and integrated than first
```

## Philosophy

**Context is everything**: Learnability and integration are not absolute—they're relative to a team, project, and moment in time.

**Developer experience is measurable**: Though often dismissed as subjective, the qualities that make a library easy to learn and easy to integrate are specific, decomposable, and evaluable.

**Comparison reveals truth**: A library with "good documentation" in isolation might have terrible documentation relative to its competitors. Ranking forces comparative thinking.

**Integration costs are underestimated**: Teams evaluate libraries on features and performance while treating integration as an afterthought. This function gives integration equal weight to learnability.

**Learnability is a relationship**: The same library is trivially learnable for one team and impossibly opaque for another. The function requires project context to make this relationship explicit.

## Use Cases

- **Technology evaluation**: Choose between competing libraries given your specific stack and team
- **Architecture reviews**: Assess whether proposed new dependencies will integrate cleanly
- **Onboarding assessment**: Evaluate your stack's newcomer-friendliness relative to alternatives
- **Migration planning**: Select replacement libraries based on integration fit, not just capability
- **Stack standardization**: Find libraries that work well across diverse project contexts

## Example

```json
{
  "items": [
    "React Query: 45k stars, comprehensive TypeScript, extensive docs, useQuery hooks, Paradigm: Declarative React hooks, Large ecosystem with plugins",
    "SWR: 29k stars, simple useSWR interface, lean React hooks, minimal abstractions, fast adoption"
  ],
  "context": "Early-stage React startup, 5 developers with 2-3 years experience, need to ship MVP in 3 months, prefer simplicity over extensive customization"
}
```

Output: `[0.35, 0.65]`

In this context, SWR scores higher because its simpler API and faster onboarding align better with the startup's aggressive timeline and preference for simplicity.

## Implementation Details

- **Function Type**: `vector.function`
- **Tasks**: 3 inline vector completion tasks (Learnability with 2 responses, Integration with 3 responses, Holistic with 4 responses)
- **Maps**: 3 input maps, one per task, allowing parallel evaluation of each library against all evaluation criteria
- **Output**: Probability distribution (sum ≈ 1) combining all task outputs
