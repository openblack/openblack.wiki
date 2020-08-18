The primitives are:
## Setup Controls
- `class SetupControl {};`
- `class SetupButton : public SetupControl {};`
- `class SetupSlider : public SetupControl {};`
- `class SetupEdit : public SetupControl {};`
- `class SetupStaticText : public SetupControl {};`
- `class SetupStaticTextNoHit : public SetupStaticText {};`
- `class SetupList : public SetupControl {};`
- `class SetupMultiList : public SetupList {};`
- `class SetupBigButton : public SetupButton {};`
- `class SetupTabButton : public SetupButton {};`
- `class SetupPictureButton : public SetupButton {};`
- `class SetupCheckBox : public SetupButton {};`
- `class SetupHLineGraph : public SetupButton {};`
- `class SetupColourPicker : public SetupButton {};`
- `class SetupMP3Button : public SetupButton {};`
- `class SetupVBarGraph : public SetupButton {};`
- `class SetupHSBarGraph : public SetupVBarGraph {};`

## Dialog Boxes
- `class DialogBoxBase {};`
- `class DialogBoxOptions : public DialogBoxBase {};`
- `class DialogBoxKeyBindings : public DialogBoxBase {};`
- `class DialogBoxImmersion : public DialogBoxBase {};`
- `class MiniDialogBoxOptions : public DialogBoxBase {};`
- `class DialogBoxSaveMessage : public DialogBoxBase {};`
- `class LoadingBox : public DialogBoxBase {};`
- `class CDBox : public DialogBoxBase {};`
- `class NewProfileBox : public DialogBoxBase {};`
- `class MainMenu : public DialogBoxBase {};`
- `class MultiplayerConditionBox : public DialogBoxBase {};`
- `class EndGameBox : public DialogBoxBase {};`
- `class StatsBox : public DialogBoxBase {};`
- `class HistoryBox : public DialogBoxBase {};`
- `class ChannelBox : public DialogBoxBase {};`
- `class SkirmishGameBox : public DialogBoxBase {};`
- `class ProfileEditor : public DialogBoxBase {};`
- `class RegisterBox : public DialogBoxBase {};`
- `class SetupMultiplayerMain : public DialogBoxBase {};`
- `class GatheringBox : public DialogBoxBase {};`
- `class TattooEditor : public DialogBoxBase {};`
- `class SetupOnlineLandscapes : public DialogBoxBase {};`
- `class StartGameBox : public DialogBoxBase {};`
- `class EditingDebugBox : public DialogBoxBase {};`
- `class GSLobbyBox : public DialogBoxBase {};`
- `class SkipBox : public DialogBoxBase {};`
- `class LobbyBox : public DialogBoxBase {};`
- `class LoginBox : public DialogBoxBase {};`
- `class SetupLandscapeBox : public DialogBoxBase {};`
- `class SpellSetupBox : public DialogBoxBase {};`
- `class IPSpecialDialog : public DialogBoxBase {};`
- `class MPFEChannelSelector : public DialogBoxBase {};`
- `class MPFECreateGame : public DialogBoxBase {};`
- `class MPFEChooseConnection : public DialogBoxBase {};`
- `class MPFEFindGame : public DialogBoxBase {};`
- `class MPFELogin : public DialogBoxBase {};`


