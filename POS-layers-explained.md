# Part I

```mermaid
flowchart TD
    subgraph <meta>
    IMetaUpdater --> IJournalWriter --> IJournalLogBuffer
    IJournalLogBuffer --> MetaFileIntf
    MetaFileIntf --> MetaFsIoScheduler
    MetaFsIoScheduler --> MioHandler
    MioHandler --> MetaStorageSubsystem    
    end
    MetaStorageSubsystem --> |IssueWriteEvent|EventScheduler
    MetaStorageSubsystem --> |Dest != SSD|IIOSubmitHandler
    IJournalWriter --> |CheckpointSubmission|EventScheduler
    
    subgraph <iopath>
    EventScheduler -.-> |IssueWriteEvent|IIOSubmitHandler
    IIOSubmitHandler --> IODispatcher
    IODispatcher --> IODispatcherSubmission
    IODispatcherSubmission --> UnvmeSsd
    UnvmeSsd --> UnvmeDrv
    UnvmeDrv --> UnvmeCmd
    end
    UnvmeCmd --> |spdk_nvme_ns_cmd_*|SPDK
    SPDK --> SSD
    SSD[(Database)]
```