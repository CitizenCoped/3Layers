# AI PROJECT OPERATING SYSTEM

## Karpathy 3-Layer Project Planner

Use the Spec, Verifier, and Environment layers to turn vague AI prompting into a repeatable project system. Click each layer to expand examples, then complete the framework and generate a project-ready AI prompt.

## Interactive Infographic: The 3 Layers

Click a layer to open a concise implementation guide with examples.

### Layer 1: SPEC

Define exactly what should be built, why it matters, and what success looks like.

The Spec converts a vague request into a precise operating brief: goal, audience, context, deliverables, constraints, inputs, and acceptance criteria.

- Goal
- Context
- Audience
- Inputs
- Deliverables
- Constraints
- Success Criteria

### Layer 2: VERIFIER

Check whether the output is correct, useful, and aligned with the Spec.

The Verifier prevents polished but wrong AI work by defining tests, review criteria, evidence sources, and revision loops before work begins.

- Rubric
- Tests
- Evidence
- Critic Review
- Edge Cases
- Revision Loop

### Layer 3: ENVIRONMENT

Create the workspace, memory, tools, and guardrails that let AI keep doing good work.

The Environment includes project instructions, source organization, reusable workflows, storage, database integration, and safe operating rules.

- Project Instructions
- Knowledge Base
- Tools
- Database
- Guardrails
- Logs

## Checklist Framework

Paste or write the information that completes each part of the 3-layer plan.

### Layer 1: Spec

- Project name
- Primary goal
- Audience / end users
- Context and background
- Inputs / source materials
- Deliverables
- Constraints
- Success criteria

### Layer 2: Verifier

- Evaluation rubric
- Tests and checks
- Evidence sources
- Edge cases / risks
- Revision loop

### Layer 3: Environment

- Project instructions
- Knowledge base structure
- Tools and stack
- Database save plan
- Guardrails

## Generated AI Project Prompt

Click "Generate AI Project Prompt" after completing the checklist.

## Neon Database Integration Notes

This page saves locally in your browser now. For Neon Postgres, connect it through a backend API so your database URL and credentials stay private.

Suggested table:

```sql
CREATE TABLE ai_layer_plans (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_name TEXT NOT NULL,
  plan JSONB NOT NULL,
  generated_prompt TEXT,
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);
```

Suggested API routes:

- `POST /api/plans` -> save a plan to Neon
- `GET /api/plans/:id` -> load a saved plan
- `PUT /api/plans/:id` -> update a plan
- `GET /api/plans` -> list saved plans

## Save Readiness Checklist

- Every Spec field has enough detail for an AI agent to start work.
- The Verifier includes concrete tests, not just subjective review.
- The Environment defines tools, database storage, guardrails, and project instructions.
- Private credentials will only be stored server-side.
- The generated prompt is ready to paste into a new AI project.
