```
<Ableton
MajorVersion
MinorVersion
// Schema version numbers.

SchemaChangeCount
// Presumably number of changes made to the schema including the changes for this version.

Creator
// Program name eg. "Ableton Live 10.0.1".

Revision
// A hash string, probably refers to either Ableton build or schema version.
>
  <LiveSet>
    NextPointeeId
    OverwriteProtectionNumber 
    LomId
    LomIdView
    GlobalQuantisation
    AutoQuantisation
    ...

    <Tracks />
    <MasterTrack />
    <PreHearTrack />
    <SendsPre />
    <SceneNames />
    <Transport />
    <SongMasterValues />
    <Grid />
    <ScaleInformation />
    <TimeSelection />
    <SequencerNavigator />
    <ContentSplitterProperties />
    <Locators />
    <GroovePool />
    <AutoColorPickerForPlayerAndGroupTracks />
    <AutoColorPickerForReturnAndMasterTracks />
    <ViewStates />
```