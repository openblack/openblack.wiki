Each room has its own class. 

### Temple Room
```c++
TempleRoom::.OnEnterRoom(void);
TempleRoom::.OnClearMap(void);
TempleRoom::.FindProperTextOffset(unsigned long, long);
TempleRoom::.DestroyCommon(void);
TempleRoom::.InitCommon(void);
TempleRoom::.AddNewLine(wchar_t *);
TempleRoom::.EndText(wchar_t *);
TempleRoom::.ClearText(wchar_t *);
TempleRoom::.SetCameraToLookAtSubMesh(unsigned long, float, float, float);
TempleRoom::.UpdateKeyboard(LH_KEY, unsigned short);
TempleRoom::.UpdateMouse(LHCoord, INTERFACE_MESSAGE_TYPES);
TempleRoom::.ResetScrollTexture(LH3DTexture *, unsigned long);
TempleRoom::.TriggerIntroCamera(bool, Zoomer3d *, Zoomer3d *);
TempleRoom::.DrawAdditional(bool);
TempleRoom::.Draw(void);
TempleRoom::.PreDraw(void);
TempleRoom::.Update(void);
TempleRoom::.FormatTextureForScroll(LH3DTexture *, GatheringText *, wchar_t *, unsigned long, SubmeshName *);
TempleRoom::.StartFadeToOutsideWorld(void);
TempleRoom::.LoadOptionData(char *, unsigned long, int( * *)(CallbackData &), int( * *)(CallbackData &), ControlDescriptionData *);
TempleRoom::.CloseEngine(void);
TempleRoom::.InitEngine(char *, char *, char *, char *);
mangled.txt:87: Unknown modifier: "d".
.__dt__10TempleRoomFv
mangled.txt:88: Unknown modifier: "c".
.__ct__10TempleRoomFPCc
TempleRoom::.DrawNameScrolls(int, int, int, wchar_t * *, unsigned long *[3], float, float);
TempleRoom::.InitNameScrolls(char * *, int);
mangled.txt:91: Unknown modifier: "s".
.__sinit_TempleRoom_cpp
TempleRoom::.SeeIfAnyCuttingUpOfTheTextNeedsDoing(wchar_t *, wchar_t *);
TempleRoom::.SubstituteText(wchar_t *, wchar_t *, wchar_t *);
TempleRoom::.SubstituteInteger(wchar_t *, wchar_t *, unsigned long);
TempleRoom::.AddText(wchar_t *, unsigned long, unsigned long);
TempleRoom::.AddRawText(wchar_t *, wchar_t *);