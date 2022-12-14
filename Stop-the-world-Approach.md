```mermaid
sequenceDiagram
  participant JournalWriter
  participant LogWriteHandler
  participant BufferOffsetAllocator
  participant LogGroupReleaser
  participant EventScheduler
  participant CheckpointSubmission
  participant CheckpointManager
  participant CheckpointHandler
  participant Mapper
  participant ContextManager

  JournalWriter->>LogWriteHandler: AddLog()
  Note left of JournalWriter: Submitted user I/O
  LogWriteHandler->>BufferOffsetAllocator: AllocateBuffer()
  BufferOffsetAllocator->>BufferOffsetAllocator: _TryToSetFull()
  BufferOffsetAllocator->>LogGroupReleaser: MarkLogGroupFull()
  LogGroupReleaser->>LogGroupReleaser: _TriggerCheckpoint()
  LogGroupReleaser->>EventScheduler: CheckpointSubmission
  EventScheduler-->>CheckpointSubmission: Execute()
  CheckpointSubmission->>CheckpointManager: RequestCheckpoint()
  CheckpointManager->>CheckpointManager: SeqCtrl Lock
  CheckpointManager->>CheckpointHandler: Start()
  CheckpointHandler->>Mapper: FlushDirtyMpages()
  Mapper->>CheckpointHandler: memcpy'd & I/O submitted
  CheckpointHandler->>ContextManager: FlushContexts()
  CheckpointManager->>CheckpointManager: SeqCtrl Unlock
```
