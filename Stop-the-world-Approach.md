```mermaid
sequenceDiagram
  participant JournalWriter
  participant LogWriteHandler
  participant BufferOffsetAllocator
  participant CheckpointManager
  participant CheckpointHandler
  participant WriteSubmission
  participant User
  JournalWriter->>LogWriteHandler: AddLog()
  Note left of JournalWriter: Submitted user I/O
  LogWriteHandler->>BufferOffsetAllocator: AllocateBuffer()
  BufferOffsetAllocator->>BufferOffsetAllocator: _TryToSetFull()
```
