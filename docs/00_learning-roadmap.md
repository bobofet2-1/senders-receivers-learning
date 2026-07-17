# 00 - Learning Roadmap

## Goal

Build practical Senders/Receivers skills with `stdexec`, progressing from core concepts to composed pipelines and cancellation-aware flows.

## Track structure

### Foundation (Lessons 01-03)

- **01** Sender/Receiver mental model: sender, receiver, operation state, `start`
- **02** First pipeline: `just` -> `then` -> `sync_wait`
- **03** Completion channels: value/error/stopped basics

### Core composition (Lessons 04-07)

- **04** Value chaining with `let_value`
- **05** Error path composition with `upon_error`
- **06** Parallel composition with `when_all`
- **07** Scheduling basics and execution context boundaries

### Applied track (Lessons 08-10)

- **08** Threading and scheduler-driven work
- **09** Cancellation propagation and stopped handling
- **10** Mini capstone pipeline with explicit value/error/stopped behavior

## Conventions for every lesson

Each lesson must add both:

- `docs/NN_<topic>.md` (concept + short notes)
- `src/NN_<topic>.cpp` (standalone runnable sample)

Naming:

- Lesson numbers are two-digit prefixes (`01`, `02`, ...)
- File stems should be short and consistent across docs/src for the same lesson

## Definition of done per lesson

1. The source file compiles in the project build.
2. The sample demonstrates one primary concept clearly.
3. The doc explains expected behavior and output at a practical level.
