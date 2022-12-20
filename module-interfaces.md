```mermaid
sequenceDiagram
  participant IOPath
  participant Meta
  participant SRM
  IOPath->>Meta: IMetaUpdater::UpdateBlockMap(volumeIo, callback) -> int
  IOPath->>Meta: IMetaUpdater::UpdateStripeMap(stripe, callback) -> int
  SRM->>Meta: IMetaUpdater::UpdateGcMap(stripe, mapUpdateInfoList, invalidSegCnt, callback) -> int
  IOPath->>Meta: IVSAMap::GetVSAs(volumeId, startRba, numBlks, vsaArray) -> int
  SRM->>Meta: IVSAMap::GetVSAInternal(volumeId, rba, caller) -> VirtualBlkAddr
  IOPath->>Meta: IVSAMap::GetRandomVSA(rba) -> VirtualBlkAddr
```