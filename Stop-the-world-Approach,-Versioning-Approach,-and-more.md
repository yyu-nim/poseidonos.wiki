```mermaid
sequenceDiagram
  participant JournalWriter
  participant LogWriteHandler
  participant BufferOffsetAllocator
  participant DirtyMapManager
  participant LogGroupReleaser
  participant LogGroupResetCompletedEvent
  participant LogGroupFooterWriteEvent
  participant ResetLogGroup
  participant EventScheduler
  participant CheckpointSubmission
  participant CheckpointManager
  participant CheckpointCompletion
  participant CheckpointHandler
  participant Mapper
  participant CheckpointMetaFlushCompleted
  participant ContextManager
  participant ContextIoManager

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
  ContextManager->>ContextIoManager: FlushContexts()
  ContextIoManager->>ContextManager: memcpy'd & I/O submitted
  ContextManager->>CheckpointHandler: SUCCESS
  CheckpointHandler->>CheckpointManager: SUCCESS
  CheckpointManager->>CheckpointManager: SeqCtrl Unlock
  ContextIoManager-->>ContextIoManager: _FlushCompleted()
  ContextIoManager->>EventScheduler: CheckpointMetaFlushCompleted
  EventScheduler-->>CheckpointMetaFlushCompleted: Execute()
  CheckpointMetaFlushCompleted->>CheckpointHandler: FlushCompleted()
  CheckpointHandler->>CheckpointHandler: _TryToComplete()
  CheckpointHandler->>EventScheduler: CheckpointCompletion
  EventScheduler-->>CheckpointCompletion: Execute()
  CheckpointCompletion->>CheckpointManager: CheckpointCompleted()
  CheckpointManager->>EventScheduler: ResetLogGroup
  EventScheduler-->>ResetLogGroup: Execute()
  ResetLogGroup->>LogGroupFooterWriteEvent: Execute()
  LogGroupFooterWriteEvent-->>LogGroupResetCompletedEvent: Execute()
  LogGroupResetCompletedEvent->>LogGroupReleaser: LogGroupResetCompleted()
  LogGroupReleaser->>DirtyMapManager: LogFilled()
  LogGroupReleaser->>BufferOffsetAllocator: LogFilled()
  LogGroupReleaser->>LogWriteHandler: LogFilled()
```
