```mermaid
sequenceDiagram
  participant IOPath
  participant Meta
  participant SRM
  IOPath->>Meta: IMetaUpdater::UpdateBlockMap(volumeIo, callback)
  IOPath->>Meta: IMetaUpdater::UpdateStripeMap(stripe, callback)
  SRM->>Meta: IMetaUpdater::UpdateGcMap(stripe, mapUpdateInfoList, invalidSegCnt, callback)

```