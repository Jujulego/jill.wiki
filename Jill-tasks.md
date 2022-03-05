## Task status
Tasks starts with the "ready" state, then follow this state diagram:
```mermaid
stateDiagram-v2
  blocked --> ready: every deps is done
  blocked --> failed: some deps failed
  ready --> blocked: waiting some deps
  ready --> running: start task
  running --> failed: task failed (exit != 0)
  running --> done: task successful (exit = 0)
```