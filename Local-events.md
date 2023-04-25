References events, event types and where to find them (anchors to quickly find what you need, and filename on hover for the types)
- [Game events](#game-events)
- [Event types](#event-types)

## Game events

#### **Assets.Main** events
- OnMainLoaded ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnPostMainLoaded ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnRender ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnUpdate ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnQuit ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Api.CameraApi** events
- OnCameraMovement ([CameraMovementEvent](#CameraMovementEvent "Go to definition"))
- OnCameraRotation ([CameraRotationEvent](#CameraRotationEvent "Go to definition"))
- OnCameraSpinAroundPosition ([IntEvent](#IntEvent "Go to definition"))
- OnSetCameraPositionExplicitly ([Vector3Event](#Vector3Event "Go to definition"))
- OnSetCameraRotationExplicitly ([QuaternionEvent](#QuaternionEvent "Go to definition"))
- OnStartDragCamera ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnStartSpinCamera ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnStopDragCamera ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnStopSpinCamera ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnDragCamera ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnSpinCamera ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnInvertCamera ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnInvertCameraOff ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnToggleInvertCamera ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnResetCamera ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnToggleLockCamera ([BoolEvent](#BoolEvent "Go to definition"))
- OnSetCameraFilters ([CameraFilterEvent](#CameraFilterEvent "Go to definition"))
- OnEnableCinematicMode ([BoolEvent](#BoolEvent "Go to definition"))


#### **Assets.Api.ClientApi** events
- OnInspectProperty ([InspectPropertyEvent](#InspectPropertyEvent "Go to definition"))
- OnInspectPosition ([InspectPositionEvent](#InspectPositionEvent "Go to definition"))
- OnInspectArrow ([InspectAngleEvent](#InspectAngleEvent "Go to definition"))
- OnInspectLine ([InspectLineEvent](#InspectLineEvent "Go to definition"))
- OnInspectRect ([InspectRectEvent](#InspectRectEvent "Go to definition"))
- OnUninspectAll ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnUninspectProperty ([TextEvent](#TextEvent "Go to definition"))
- OnUninspectPosition ([TextEvent](#TextEvent "Go to definition"))
- OnUninspectArrow ([TextEvent](#TextEvent "Go to definition"))
- OnUninspectLine ([TextEvent](#TextEvent "Go to definition"))
- OnUninspectRect ([TextEvent](#TextEvent "Go to definition"))
- OnGridInspectorToggle ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnCollisionInspectorToggle ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnAttachText ([UnitTextEvent](#UnitTextEvent "Go to definition"))


#### **Assets.Api.EnvironmentApi** events
- OnSetLightingTheme ([TextEvent](#TextEvent "Go to definition"))
- OnEnableGridOverlay ([BoolEvent](#BoolEvent "Go to definition"))
- OnSetActiveGridOverlay ([BoolEvent](#BoolEvent "Go to definition"))
- OnSetShadowQuality ([ShadowQualityEvent](#ShadowQualityEvent "Go to definition"))
- OnEnableEnvironmentEffects ([BoolEvent](#BoolEvent "Go to definition"))


#### **Assets.Api.HudApi** events
- OnSetWestEnemiesRemaining ([IntEvent](#IntEvent "Go to definition"))
- OnSetEastEnemiesRemaining ([IntEvent](#IntEvent "Go to definition"))
- OnPannedCameraToTowers ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnPannedCameraToDefender ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnRefreshHudProperty ([HudPropertyRefreshEvent](#HudPropertyRefreshEvent "Go to definition"))
- OnSetWaveTimerInfo ([WaveTimerEvent](#WaveTimerEvent "Go to definition"))
- OnSetWaveNumber ([IntEvent](#IntEvent "Go to definition"))
- OnSetWaveTimerEndTick ([SetWaveTimerTickEvent](#SetWaveTimerTickEvent "Go to definition"))
- OnSetWaveTimerPaused ([BoolEvent](#BoolEvent "Go to definition"))
- OnForceRefreshUnitTooltipCache ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnToggleSectionLock ([HudSectionEvent](#HudSectionEvent "Go to definition"))
- OnApplyHudShortcut ([HudShortcutEvent](#HudShortcutEvent "Go to definition"))
- OnDoubleClickHudShortcut ([HudShortcutEvent](#HudShortcutEvent "Go to definition"))
- OnSetHudShortcut ([HudShortcutSetEvent](#HudShortcutSetEvent "Go to definition"))
- OnRefreshHudSource ([HudSectionEvent](#HudSectionEvent "Go to definition"))
- OnRefreshActions ([RefreshActionsEvent](#RefreshActionsEvent "Go to definition"))
- OnSetHudSource ([HudSourceChangedEvent](#HudSourceChangedEvent "Go to definition"))
- OnPostSetHudSource ([HudSectionEvent](#HudSectionEvent "Go to definition"))
- OnLoadViewExplicitly ([TextEvent](#TextEvent "Go to definition"))
- OnLoadView ([TextEvent](#TextEvent "Go to definition"))
- OnLoadPopup ([TextEvent](#TextEvent "Go to definition"))
- OnSetHudTheme ([TextEvent](#TextEvent "Go to definition"))
- OnPostSetHudTheme ([TextEvent](#TextEvent "Go to definition"))
- OnSetMinimapImage ([TextEvent](#TextEvent "Go to definition"))
- OnEnteredGame ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnEnteredGameDynamicEvents ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnEnablePingChooser ([PlayerPingChooserEvent](#PlayerPingChooserEvent "Go to definition"))
- OnPingMinimap ([PlayerPingEvent](#PlayerPingEvent "Go to definition"))
- OnLoadPopupOk ([HeaderContentEvent](#HeaderContentEvent "Go to definition"))
- OnLoadPopupOkSilent ([HeaderContentEvent](#HeaderContentEvent "Go to definition"))
- OnLoadPopupOkCompact ([HeaderContentEvent](#HeaderContentEvent "Go to definition"))
- OnLoadPopupCrashOk ([HeaderContentEvent](#HeaderContentEvent "Go to definition"))
- OnLoadUnclickablePopup ([HeaderContentEvent](#HeaderContentEvent "Go to definition"))
- OnLoadPopupOkWithCallback ([OnOkPopupWithCallbackEvent](#OnOkPopupWithCallbackEvent "Go to definition"))
- OnLoadClientNotification ([ClientNotificationEvent](#ClientNotificationEvent "Go to definition"))
- OnSetMinimapScale ([FloatEvent](#FloatEvent "Go to definition"))
- OnTriggerHideBottomBox ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnBack ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnShowTrophyUnlockedPopup ([TextEvent](#TextEvent "Go to definition"))
- OnEnableScoreboard ([BoolEvent](#BoolEvent "Go to definition"))
- OnWriteGameChatOutput ([TextEvent](#TextEvent "Go to definition"))
- OnSetGameChatInput ([TextEvent](#TextEvent "Go to definition"))
- OnWriteChatOutput ([ChatOutputEvent](#ChatOutputEvent "Go to definition"))
- OnSendChatRoomMessage ([TextEvent](#TextEvent "Go to definition"))
- OnRefreshScoreboardText ([RefreshScoreboardEvent](#RefreshScoreboardEvent "Go to definition"))
- OnRefreshScoreboardName ([RefreshScoreboardEvent](#RefreshScoreboardEvent "Go to definition"))
- OnPostRefreshScoreboardName ([RefreshScoreboardEvent](#RefreshScoreboardEvent "Go to definition"))
- OnSetScoreboardGridName ([ScoreboardGridValueEvent](#ScoreboardGridValueEvent "Go to definition"))
- OnSetScoreboardGridIcon ([ScoreboardGridValueEvent](#ScoreboardGridValueEvent "Go to definition"))
- OnSetScoreboardGridUnitId ([ScoreboardGridIdValueEvent](#ScoreboardGridIdValueEvent "Go to definition"))
- OnHideScoreboardGrid ([ScoreboardGridEvent](#ScoreboardGridEvent "Go to definition"))
- OnHideScoreboardBottomBoxIcon ([ScoreboardBottomBoxEvent](#ScoreboardBottomBoxEvent "Go to definition"))
- OnSetScoreboardBottomBoxName ([ScoreboardBottomBoxValueEvent](#ScoreboardBottomBoxValueEvent "Go to definition"))
- OnSetScoreboardBottomBoxIcon ([ScoreboardBottomBoxValueEvent](#ScoreboardBottomBoxValueEvent "Go to definition"))
- OnRefreshMinimapStats ([RefreshMinimapStatsEvent](#RefreshMinimapStatsEvent "Go to definition"))
- OnRefreshSpectatorLeaks ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnToggleScoreboardEnemyView ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnRefreshGoldRemaining ([IntEvent](#IntEvent "Go to definition"))
- OnRefreshStickerLoadingProgress ([RefreshStickerLoadingProgressEvent](#RefreshStickerLoadingProgressEvent "Go to definition"))
- OnRefreshSticker ([RefreshStickerEvent](#RefreshStickerEvent "Go to definition"))
- OnRefreshLoadingStickerSuffix ([PlayerTextEvent](#PlayerTextEvent "Go to definition"))
- OnRefreshLoadingStickerExtras ([RefreshLoadingStickerExtrasEvent](#RefreshLoadingStickerExtrasEvent "Go to definition"))
- OnToggleHudEnabled ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnSetHudEnabled ([BoolEvent](#BoolEvent "Go to definition"))
- OnEnableSpectatorMode ([BoolEvent](#BoolEvent "Go to definition"))
- OnAddMatchModifier ([MatchModifierEvent](#MatchModifierEvent "Go to definition"))
- OnRefreshClientModifiers ([MatchModifiersEvent](#MatchModifiersEvent "Go to definition"))
- OnAimAbility ([UnitEvent](#UnitEvent "Go to definition"))
- OnActivateAimer ([AimerEvent](#AimerEvent "Go to definition"))
- OnCancelAimer ([AimerEvent](#AimerEvent "Go to definition"))
- OnShowTowerSquares ([BoolEvent](#BoolEvent "Go to definition"))
- OnUnitUpgradeRequested ([UnitProductionEvent](#UnitProductionEvent "Go to definition"))
- OnUnitIssuedOrder ([UnitOrderEvent](#UnitOrderEvent "Go to definition"))
- OnDisplayGameText ([GameTextMessageEvent](#GameTextMessageEvent "Go to definition"))
- OnAttemptResearch ([TextEvent](#TextEvent "Go to definition"))
- OnSetOptionValue ([SetOptionValueEvent](#SetOptionValueEvent "Go to definition"))
- OnSetOptionEnabled ([SetOptionEnabledEvent](#SetOptionEnabledEvent "Go to definition"))
- OnSetChatRoomProperties ([ChatRoomDetailsEvent](#ChatRoomDetailsEvent "Go to definition"))
- OnRefreshChatRoomSubscribers ([ChatRoomSubscribersEvent](#ChatRoomSubscribersEvent "Go to definition"))
- OnRedrawChatRoomSubscribers ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnSetPlayersOnline ([TextEvent](#TextEvent "Go to definition"))
- OnRefreshPartyMembers ([PartyMembersEvent](#PartyMembersEvent "Go to definition"))
- OnRefreshPartyChatMembers ([PartyMembersUpdateEvent](#PartyMembersUpdateEvent "Go to definition"))
- OnRefreshSidebarProfile ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnClearChat ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnClearIngameChat ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnRefreshProfile ([RefreshProfileEvent](#RefreshProfileEvent "Go to definition"))
- OnForceRefreshFriends ([BoolEvent](#BoolEvent "Go to definition"))
- OnRefreshFriends ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnRedrawFriendsUI ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnSendFriendRequest ([TextEvent](#TextEvent "Go to definition"))
- OnUnfriend ([TextEvent](#TextEvent "Go to definition"))
- OnSetChatInput ([TextEvent](#TextEvent "Go to definition"))
- OnMute ([TextBoolEvent](#TextBoolEvent "Go to definition"))
- OnUnmute ([TextBoolEvent](#TextBoolEvent "Go to definition"))
- OnReceiveFriendRequest ([SteamIdEvent](#SteamIdEvent "Go to definition"))
- OnRefreshPostGameStats ([PostGameStatsPropertiesEvent](#PostGameStatsPropertiesEvent "Go to definition"))
- OnRefreshPostGameWaves ([PostGameWavesPropertiesEvent](#PostGameWavesPropertiesEvent "Go to definition"))
- OnRefreshPostGameBuilds ([PostGameBuildsPopertiesEvent](#PostGameBuildsPopertiesEvent "Go to definition"))
- OnRefreshPostGameGraphs ([PostGameGraphsPropertiesEvent](#PostGameGraphsPropertiesEvent "Go to definition"))
- OnScoreboardActivated ([BoolEvent](#BoolEvent "Go to definition"))
- OnMiniScoreboardActivated ([BoolEvent](#BoolEvent "Go to definition"))
- OnQueueHireUnit ([PlayerUnitProductionEvent](#PlayerUnitProductionEvent "Go to definition"))
- OnCancelQueueHireUnit ([PlayerUnitProductionEvent](#PlayerUnitProductionEvent "Go to definition"))
- OnQueueTrainUnit ([PlayerUnitProductionEvent](#PlayerUnitProductionEvent "Go to definition"))
- OnCancelQueueTrainUnit ([PlayerUnitProductionEvent](#PlayerUnitProductionEvent "Go to definition"))
- OnQueueResearch ([PlayerUnitResearchEvent](#PlayerUnitResearchEvent "Go to definition"))
- OnCancelQueueResearch ([PlayerUnitResearchEvent](#PlayerUnitResearchEvent "Go to definition"))
- OnTrySellOrDowngradeUnits ([UnitListOrderEvent](#UnitListOrderEvent "Go to definition"))
- OnRenderChatRoomChatMessage ([RenderChatRoomChatMessageEvent](#RenderChatRoomChatMessageEvent "Go to definition"))
- OnSendChatWhisper ([SendChatWhisperEvent](#SendChatWhisperEvent "Go to definition"))
- OnChangeChatRoom ([ChangeChatRoomEvent](#ChangeChatRoomEvent "Go to definition"))
- OnGetSubscriberCount ([GetChatSubscribersEvent](#GetChatSubscribersEvent "Go to definition"))
- OnSendSystemChatMessage ([SystemChatMessageEvent](#SystemChatMessageEvent "Go to definition"))
- OnRenderAndSendInGameChatMessage ([SendInGameChatMessageEvent](#SendInGameChatMessageEvent "Go to definition"))
- OnSendInGameChatMessage ([TextEvent](#TextEvent "Go to definition"))
- OnGetRecentlyWhisperedPlayFabIds ([GetRecentlyWhisperedEvent](#GetRecentlyWhisperedEvent "Go to definition"))
- OnSendPartyChatMessage ([TextEvent](#TextEvent "Go to definition"))
- OnSendGuildChatMessage ([TextEvent](#TextEvent "Go to definition"))


#### **Assets.Api.InputApi** events
- OnScreenClick ([ScreenClickEvent](#ScreenClickEvent "Go to definition"))
- OnScreenClickHardcoded ([ScreenClickEvent](#ScreenClickEvent "Go to definition"))
- OnChatToggle ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnGroundClick ([GroundClickEvent](#GroundClickEvent "Go to definition"))


#### **Assets.Api.LobbyApi** events
- OnSearchForGame ([SearchForGameEvent](#SearchForGameEvent "Go to definition"))
- OnCancelSearchForGame ([CancelSearchForGameEvent](#CancelSearchForGameEvent "Go to definition"))
- OnMatchedWithLobbyServer ([LobbyConnectionEvent](#LobbyConnectionEvent "Go to definition"))
- OnRequestLoginServer ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnUpdateSlotStatus ([UpdateSlotStatusEvent](#UpdateSlotStatusEvent "Go to definition"))
- OnRefreshCustomGameRooms ([RefreshCustomGameRoomsEvent](#RefreshCustomGameRoomsEvent "Go to definition"))


#### **Assets.Api.NetworkApi** events
- OnPlayerDisconnect ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Api.SelectionApi** events
- OnUnitHovered ([UnitEvent](#UnitEvent "Go to definition"))
- OnUnitUnhovered ([UnitEvent](#UnitEvent "Go to definition"))
- OnUnitClicked ([UnitEvent](#UnitEvent "Go to definition"))
- OnUnitSelected ([UnitEvent](#UnitEvent "Go to definition"))
- OnUnitDeselected ([UnitEvent](#UnitEvent "Go to definition"))
- OnUnitRightClicked ([UnitEvent](#UnitEvent "Go to definition"))
- OnSelectionCleared ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnStartBoxSelection ([Vector2Event](#Vector2Event "Go to definition"))
- OnBeginDragBoxSelection ([Vector2Event](#Vector2Event "Go to definition"))
- OnDragBoxSelection ([Vector2Event](#Vector2Event "Go to definition"))
- OnEndBoxSelection ([Vector2Event](#Vector2Event "Go to definition"))
- OnUnitFocused ([UnitEvent](#UnitEvent "Go to definition"))
- OnUnitUnfocused ([UnitEvent](#UnitEvent "Go to definition"))
- OnSelectionBecomesEmpty ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Api.SfxApi** events
- OnPlaySoundFromUnit ([UnitSoundEvent](#UnitSoundEvent "Go to definition"))
- OnPlaySoundAtPoint ([PointSoundEvent](#PointSoundEvent "Go to definition"))
- OnPlayHighPrioritySoundAtPoint ([HighPriorityPointSoundEvent](#HighPriorityPointSoundEvent "Go to definition"))
- OnPlayUnitWhatSound ([UnitWhatSoundEvent](#UnitWhatSoundEvent "Go to definition"))
- OnPlayUnitDeathSound ([UnitWhatSoundEvent](#UnitWhatSoundEvent "Go to definition"))
- OnPlayGlobalSound ([GlobalSoundEvent](#GlobalSoundEvent "Go to definition"))
- OnPlayAnnouncerSound ([GlobalSoundEvent](#GlobalSoundEvent "Go to definition"))
- OnPlayBackgroundMusic ([BackgroundMusicEvent](#BackgroundMusicEvent "Go to definition"))
- OnPlaySpecialTheme ([SpecialThemeEvent](#SpecialThemeEvent "Go to definition"))
- OnStopBackgroundMusic ([BoolEvent](#BoolEvent "Go to definition"))
- OnStopSpecialTheme ([FloatEvent](#FloatEvent "Go to definition"))
- OnPlayUISound ([UISoundEvent](#UISoundEvent "Go to definition"))
- OnSetSoundLayerVolume ([SoundLayerVolumeEvent](#SoundLayerVolumeEvent "Go to definition"))
- OnMixerLoaded ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Api.SteamApi** events
- OnSteamIdLoaded ([TextEvent](#TextEvent "Go to definition"))
- OnLoggedInFirstTime ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnLoggedIn ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Api.UnitApi** events
- OnUnitPlayAnimation ([UnitAnimationEvent](#UnitAnimationEvent "Go to definition"))
- OnUnitSetTransparency ([UnitFloatEvent](#UnitFloatEvent "Go to definition"))
- OnUnitKilled ([UnitKilledBountyEvent](#UnitKilledBountyEvent "Go to definition"))
- OnForceActivateUnit ([ForceActivateUnitEvent](#ForceActivateUnitEvent "Go to definition"))
- OnForceHideUnit ([UnitTimeEvent](#UnitTimeEvent "Go to definition"))
- OnHideUnitMinimapIcon ([UnitEvent](#UnitEvent "Go to definition"))
- OnUnitHired ([PlayerUnitProductionEvent](#PlayerUnitProductionEvent "Go to definition"))
- OnAnyUnitHired ([PlayerUnitProductionEvent](#PlayerUnitProductionEvent "Go to definition"))
- OnSetForcedBuildingType ([TextEvent](#TextEvent "Go to definition"))
- OnSetForcedUpgradeType ([TextEvent](#TextEvent "Go to definition"))
- OnSetForcedUnitSoldType ([TextEvent](#TextEvent "Go to definition"))
- OnSetForcedUnitHireType ([TextEvent](#TextEvent "Go to definition"))
- OnSetTownDisabled ([TextEvent](#TextEvent "Go to definition"))
- OnSetBarracksDisabled ([TextEvent](#TextEvent "Go to definition"))
- OnSetSellingEnabled ([TextEvent](#TextEvent "Go to definition"))
- OnSetKingUpgradesDisabled ([TextEvent](#TextEvent "Go to definition"))
- OnMyNextTowerSynced ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Api.VfxApi** events
- OnMissileCreated ([MissileCreatedEvent](#MissileCreatedEvent "Go to definition"))
- OnMissilePostCreated ([MissileCreatedEvent](#MissileCreatedEvent "Go to definition"))
- OnMissileDestroyed ([MissileDestroyedEvent](#MissileDestroyedEvent "Go to definition"))
- OnEffectCreated ([EffectCreatedEvent](#EffectCreatedEvent "Go to definition"))
- OnEffectPostCreated ([EffectCreatedEvent](#EffectCreatedEvent "Go to definition"))
- OnEffectDestroyed ([EffectEvent](#EffectEvent "Go to definition"))
- OnFloatingTextCreated ([FloatingTextCreatedEvent](#FloatingTextCreatedEvent "Go to definition"))
- OnFloatingTextPostCreated ([FloatingTextCreatedEvent](#FloatingTextCreatedEvent "Go to definition"))
- OnEffectAttached ([EffectAttachedEvent](#EffectAttachedEvent "Go to definition"))


#### **Assets.Controllers.GameController** events
- OnGameLoaded ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnGamePostLoaded ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnGameLoadedFirstTime ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Controllers.HudController** events
- OnHudInitialized ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnRegisterHudBindings ([ViewEvent](#ViewEvent "Go to definition"))
- OnPostHudLoaded ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Engine.Components.ExpirationTimer** events
- OnExpiration ([Action](#Action "Go to definition"))
- OnTick ([Action](#Action "Go to definition"))
- OnUpdate ([Action](#Action "Go to definition"))


#### **Assets.Engine.Components.ReverseModelFader** events
- OnFadeFinished ([RendererEvent](#RendererEvent "Go to definition"))


#### **Assets.Features.Backend.CacheCatalogItems** events
- OnFetchedCatalog ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Features.Backend.ConsumeItems** events
- OnConsumeItemResult ([ConsumeItemEvent](#ConsumeItemEvent "Go to definition"))


#### **Assets.Features.Backend.Guilds** events
- OnSuccessfullyJoinedGuild ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnRefreshedGuildVitals ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnRefreshedGuildVitalsFirstTime ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnMyLastGuildPropertiesChanged ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnWelcomeToGuild ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnDonatedCardToGuild ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Features.Chat.ChatAutocomplete** events
- OnPreviewInputChanged ([ChatPreviewInputEvent](#ChatPreviewInputEvent "Go to definition"))


#### **Assets.Features.Chat.ChatHome** events
- OnTryJoinHomeChat ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Features.Chat.ChatInGame** events
- OnSentGameChatMessage ([PlayerGameChatMessageEvent](#PlayerGameChatMessageEvent "Go to definition"))
- OnChatMessageRendered ([PlayerChatMessageEvent](#PlayerChatMessageEvent "Go to definition"))


#### **Assets.Features.Chat.ChatMessageSending** events
- OnWriteChatInput ([TextEvent](#TextEvent "Go to definition"))
- OnSendChatCommand ([TextEvent](#TextEvent "Go to definition"))
- OnSendRegularChatMessage ([TextEvent](#TextEvent "Go to definition"))
- OnWriteConsoleInput ([TextEvent](#TextEvent "Go to definition"))
- OnSendConsoleCommand ([TextEvent](#TextEvent "Go to definition"))
- OnSendRegularConsoleMessage ([InGameChatMessageEvent](#InGameChatMessageEvent "Go to definition"))
- OnChatReloadButtonPressed ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnWhisper ([TextEvent](#TextEvent "Go to definition"))
- OnWhisperReply ([IntEvent](#IntEvent "Go to definition"))


#### **Assets.Features.Core.MapData** events
- OnAddLoadingTasks ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnMapLoaded ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnPostSceneLoaded ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnPlayerIdAssigned ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnCachedMapAndHudLoaded ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Features.Core.ReceiveServerMessages** events
- OnMercenariesReceivedUpdated ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnForceSyncUnit ([ForceSyncUnitEvent](#ForceSyncUnitEvent "Go to definition"))
- OnForceSyncHiddenUnit ([ForceSyncUnitEvent](#ForceSyncUnitEvent "Go to definition"))
- OnUnitPositionKeyframe ([UnitSetPositionEvent](#UnitSetPositionEvent "Go to definition"))
- OnWaveSpawning ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnWaveFinishedSpawning ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnBarracksDisabled ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnReceivePlaybackRate ([FloatEvent](#FloatEvent "Go to definition"))


#### **Assets.Features.Core.Rendering** events
- OnUnitRendered ([UnitEvent](#UnitEvent "Go to definition"))
- OnActiveUnitSlowTick ([UnitEvent](#UnitEvent "Go to definition"))
- OnVerifyUnitAppearance ([UnitEvent](#UnitEvent "Go to definition"))
- OnUnitHidden ([UnitEvent](#UnitEvent "Go to definition"))
- OnUnitUnhidden ([UnitEvent](#UnitEvent "Go to definition"))
- OnUnitDies ([UnitEvent](#UnitEvent "Go to definition"))
- OnUnitBecomesSelectable ([UnitBoolEvent](#UnitBoolEvent "Go to definition"))
- OnModelCreated ([ModelCreatedEvent](#ModelCreatedEvent "Go to definition"))
- OnModelPostCreated ([UnitEvent](#UnitEvent "Go to definition"))
- OnUnitModelCreated ([UnitModelCreatedEvent](#UnitModelCreatedEvent "Go to definition"))
- OnPostUnitModelCreated ([UnitModelCreatedEvent](#UnitModelCreatedEvent "Go to definition"))
- OnUnitPreviewModelCreated ([UnitStateEvent](#UnitStateEvent "Go to definition"))
- OnModelPreDestroyed ([ModelDestroyedEvent](#ModelDestroyedEvent "Go to definition"))
- OnModelPostDestroyed ([ModelDestroyedEvent](#ModelDestroyedEvent "Go to definition"))


#### **Assets.Features.Core.SyncTime** events
- OnTimeSynced ([LongEvent](#LongEvent "Go to definition"))


#### **Assets.Features.Gameplay.BuffVfx** events
- OnBuffCreated ([BuffCreatedEvent](#BuffCreatedEvent "Go to definition"))
- OnBuffDestroyed ([BuffDestroyedEvent](#BuffDestroyedEvent "Go to definition"))


#### **Assets.Features.Gameplay.Cheats** events
- OnRestartUsed ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Features.Gameplay.GameCamera** events
- OnCameraPositionChanged ([Vector3Event](#Vector3Event "Go to definition"))
- OnCameraHeightChanged ([FloatEvent](#FloatEvent "Go to definition"))


#### **Assets.Features.Gameplay.IdleStatusInGame** events
- OnWave1Idle ([BoolEvent](#BoolEvent "Go to definition"))


#### **Assets.Features.Gameplay.LevelData** events
- OnGameStartedFirstTime ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnGameBegun ([BoolEvent](#BoolEvent "Go to definition"))
- OnGamePostBegun ([BoolEvent](#BoolEvent "Go to definition"))
- OnFloorplansDoneLoading ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnCleanupEnvironment ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Features.Gameplay.LoadingScreen** events
- OnSubtaskStarted ([LoadingScreenSubtaskEvent](#LoadingScreenSubtaskEvent "Go to definition"))
- OnSubtaskFinished ([LoadingScreenSubtaskEvent](#LoadingScreenSubtaskEvent "Go to definition"))
- OnLoadingScreenFinished ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Features.Gameplay.SceneManagement** events
- OnPostSceneManagementLoaded ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Features.Gameplay.UnitAttachments** events
- OnBindUnitAttachments ([UnitEvent](#UnitEvent "Go to definition"))


#### **Assets.Features.Hud.CardEquips** events
- OnMonumentModelCreated ([ModelCreatedEvent](#ModelCreatedEvent "Go to definition"))
- OnMonumentSlotsSet ([MonumentAssignmentEvent](#MonumentAssignmentEvent "Go to definition"))


#### **Assets.Features.Hud.HudActions** events
- OnSupplierRestock ([GarrisonStockEvent](#GarrisonStockEvent "Go to definition"))


#### **Assets.Features.Hud.HudArcade** events
- OnPostSetArcadeModes ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Features.Hud.HudAutosend** events
- OnAutosendStatusRefreshed ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Features.Hud.HudCodex** events
- OnRefreshPreviewUnit ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnCleanupPreviewUnit ([BoolEvent](#BoolEvent "Go to definition"))


#### **Assets.Features.Hud.HudCustomGameRoom** events
- OnRequestGameServer ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnClickRefreshButton ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Features.Hud.HudDlc** events
- OnDlcOwnershipUpdated ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Features.Hud.HudFriends** events
- OnFinishedRefreshingFriends ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Features.Hud.HudGlobals** events
- OnEscape ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Features.Hud.HudInbox** events
- OnForcePullInboxMessages ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnInferredKickedFromGuild ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Features.Hud.HudListenForHotkey** events
- OnHotkeyBinding ([HotkeyBindingEvent](#HotkeyBindingEvent "Go to definition"))


#### **Assets.Features.Hud.HudLogin** events
- OnRequestDisplayNameSuccess ([TextEvent](#TextEvent "Go to definition"))
- OnRequestDisplayNameConfirmed ([TextEvent](#TextEvent "Go to definition"))


#### **Assets.Features.Hud.HudMainMenu** events
- OnEnterMainMenu ([BoolEvent](#BoolEvent "Go to definition"))
- OnLeaveMainMenu ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Features.Hud.HudMatchmaking** events
- OnStartSearchGame ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnStuckOnEnteringGame ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnCancelMatchmakingFinished ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Features.Hud.HudMatchModifiers** events
- OnFoundCardIngame ([TextEvent](#TextEvent "Go to definition"))


#### **Assets.Features.Hud.HudOpeningsLeaderboard** events
- OnRefreshOpeningsLeaderboard ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Features.Hud.HudOptions** events
- OnOptionsLoadedFirstTime ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnOptionsSaved ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnOptionsLoaded ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnOptionsCanceled ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Features.Hud.HudParty** events
- OnPartyRefreshed ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnPartyMembersChanged ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Features.Hud.HudPlayerStackrank** events
- OnServerRefreshedStackrank ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Features.Hud.HudPopups** events
- OnLoadAnyPopup ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnLoadPopupSound ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnHideAnyPopup ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnHidePopupSound ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Features.Hud.HudProfile** events
- OnRefreshProfileView ([UserEvent](#UserEvent "Go to definition"))


#### **Assets.Features.Hud.HudRecommendedValue** events
- OnAffordableMercenariesChanged ([BoolEvent](#BoolEvent "Go to definition"))
- OnCanAffordKingUpgrades ([BoolEvent](#BoolEvent "Go to definition"))


#### **Assets.Features.Hud.HudResources** events
- OnMythiumRefreshed ([IntEvent](#IntEvent "Go to definition"))


#### **Assets.Features.Hud.HudScreenResolution** events
- OnPostInitialResolution ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Features.Hud.HudSession** events
- OnQuitGame ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnQuitApplication ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Features.Hud.HudSidebarProfile** events
- OnSidebarProfileRefreshed ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnSidebarProfileRefreshedFirstTime ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Features.Hud.HudSingleplayer** events
- OnClickObjectivesButton ([TextEvent](#TextEvent "Go to definition"))


#### **Assets.Features.Hud.HudStore** events
- OnMysteryCardBoom ([TextEvent](#TextEvent "Go to definition"))
- OnForceRefreshShop ([InventoryEvent](#InventoryEvent "Go to definition"))
- OnRefreshCurrency ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnShowItemUnlockedPopup ([CardUnlockEvent](#CardUnlockEvent "Go to definition"))
- OnExitCardWizardWindow ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Features.Hud.HudTimedReleaseFeatures** events
- OnTimedReleaseFeaturesNewlyActive ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Features.Hud.HudTooltips** events
- OnShowTooltip ([IntEvent](#IntEvent "Go to definition"))


#### **Assets.Features.Hud.HudTutorialArrowTexts** events
- OnActivateTutorialArrowText ([TutorialArrowTextEvent](#TutorialArrowTextEvent "Go to definition"))


#### **Assets.Features.Hud.HudVfx** events
- OnEnableFullScreenEffect ([EnableFullScreenEffectEvent](#EnableFullScreenEffectEvent "Go to definition"))


#### **Assets.Features.Hud.MinimapGraphics** events
- OnPing ([PlayerPingEvent](#PlayerPingEvent "Go to definition"))


#### **Assets.Features.Hud.PlayerSlotInfo** events
- OnPlayerSlotStatusDetailsUpdated ([UpdateSlotStatusDetailsEvent](#UpdateSlotStatusDetailsEvent "Go to definition"))


#### **Assets.Features.Hud.PrivacyPolicy** events
- OnPrivacyPolicyCheckPassed ([BoolEvent](#BoolEvent "Go to definition"))


#### **Assets.Features.Hud.Scoreboard** events
- OnScoreboardNameChanged ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnScoreboardDataChanged ([ScoreboardDataChangedEvent](#ScoreboardDataChangedEvent "Go to definition"))


#### **Assets.Features.Hud.VideoOptions** events
- OnUpdateColorStyle ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Features.Hud.WaveTimer** events
- OnWaveTimerTick ([IntEvent](#IntEvent "Go to definition"))


#### **Assets.Features.Lobby.Authentication** events
- OnAuthenticated ([BoolEvent](#BoolEvent "Go to definition"))
- OnAuthenticatedWithLobby ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnUsernameReceived ([BoolEvent](#BoolEvent "Go to definition"))
- OnAuthenticatedWithGameServer ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Features.Lobby.CustomGameRoomUpdates** events
- OnJoinCustomGameRoom ([TextEvent](#TextEvent "Go to definition"))


#### **Assets.Features.Lobby.DiscordChatUpdates** events
- OnDiscordMessageReceived ([DiscordChatMessageEvent](#DiscordChatMessageEvent "Go to definition"))
- OnDiscordMessageHistoryReceived ([DiscordChatMessagesEvent](#DiscordChatMessagesEvent "Go to definition"))


#### **Assets.Features.Lobby.PartyUpdates** events
- OnReceiveNewPartyMembers ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Features.Matchmaking.ConnectToGameServer** events
- OnGameServerWelcome ([GameServerWelcomeEvent](#GameServerWelcomeEvent "Go to definition"))


#### **Assets.Features.Matchmaking.MatchmakingLevelRequirements** events
- OnMatchmakingReadyForPvpMatch ([ReadyForMatchmakingV2Event](#ReadyForMatchmakingV2Event "Go to definition"))
- OnMatchmakingReadyForNoobMatch ([ReadyForMatchmakingV2Event](#ReadyForMatchmakingV2Event "Go to definition"))


#### **Assets.Features.Matchmaking.MatchmakingSearch** events
- OnMatchmakingStarted ([MatchmakingStartedEvent](#MatchmakingStartedEvent "Go to definition"))
- OnMatchmakingMatchFound ([MatchmakingMatchFoundEvent](#MatchmakingMatchFoundEvent "Go to definition"))
- OnMatchmakingMatchFoundDetails ([MatchmakingMatchFoundDetailsEvent](#MatchmakingMatchFoundDetailsEvent "Go to definition"))
- OnMatchmakingMatchServerFound ([MatchmakingMatchServerFoundEvent](#MatchmakingMatchServerFoundEvent "Go to definition"))
- OnMatchmakingMatchCanceled ([MatchmakingMatchCanceledEvent](#MatchmakingMatchCanceledEvent "Go to definition"))
- OnMatchmakingMatchError ([MatchmakingMatchErrorEvent](#MatchmakingMatchErrorEvent "Go to definition"))
- OnMatchmakingHeartbeat ([MatchmakingMatchHeartbeatEvent](#MatchmakingMatchHeartbeatEvent "Go to definition"))
- OnMatchmakingFinished ([MatchmakingFinishedEvent](#MatchmakingFinishedEvent "Go to definition"))
- OnServerDetailsFound ([MatchmakingServerDetailsFoundEvent](#MatchmakingServerDetailsFoundEvent "Go to definition"))


#### **Assets.Features.Matchmaking.MatchmakingUpdates** events
- OnMatchmadeGameServerRequested ([MatchmadeGameRequestedEvent](#MatchmadeGameRequestedEvent "Go to definition"))
- OnMatchmakingReadyCheckFailed ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnMatchmakingRequestCanceled ([MatchmakingCanceledEvent](#MatchmakingCanceledEvent "Go to definition"))
- OnMatchFound ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnMatchFoundCanceled ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnMatchmakingRequestForbidden ([MatchmakingForbiddenEvent](#MatchmakingForbiddenEvent "Go to definition"))
- OnPartyMemberMatchFound ([PartyMemberMatchFoundEvent](#PartyMemberMatchFoundEvent "Go to definition"))


#### **Assets.Features.Matchmaking.Reconnecting** events
- OnDisconnectedFromGameServer ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnDisconnectedFromLobby ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnDisconnectedFromLogin ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnAbandonedMatchFound ([GameServerReadyEvent](#GameServerReadyEvent "Go to definition"))
- OnReconnectToGame ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnFailedToJoinMatch ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.Features.Matchmaking.SearchForGame** events
- OnReadyForMatchmakingV2 ([ReadyForMatchmakingV2Event](#ReadyForMatchmakingV2Event "Go to definition"))
- OnLeaveQueueToFormQuickMatch ([LeaveMatchmakingQueueEvent](#LeaveMatchmakingQueueEvent "Go to definition"))


#### **Assets.Features.Steam.SteamMicrotransactions** events
- OnMicrotransactionPayment ([MicrotransactionPaymentEvent](#MicrotransactionPaymentEvent "Go to definition"))
- OnSteamOverlayActivated ([BoolEvent](#BoolEvent "Go to definition"))


#### **Assets.Features.Steam.SteamP2PChat** events
- OnReceiveSteamWhisper ([ReceiveSteamWhisperEvent](#ReceiveSteamWhisperEvent "Go to definition"))


#### **Assets.Features.Steam.SteamRichPresence** events
- OnPreSetRichPresence ([SetRichPresenceEvent](#SetRichPresenceEvent "Go to definition"))
- OnPostSetRichPresence ([SetRichPresenceEvent](#SetRichPresenceEvent "Go to definition"))


#### **Assets.Services.Game** events
- DynamicOnClientTickEvents ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnChatActivated ([ToggleEvent](#ToggleEvent "Go to definition"))
- OnMenuActivated ([ToggleEvent](#ToggleEvent "Go to definition"))
- OnCtrlActivated ([ToggleEvent](#ToggleEvent "Go to definition"))
- OnShiftActivated ([ToggleEvent](#ToggleEvent "Go to definition"))
- OnAltActivated ([ToggleEvent](#ToggleEvent "Go to definition"))
- OnBoxActivated ([ToggleEvent](#ToggleEvent "Go to definition"))


#### **Assets.Services.Multiplayer** events
- OnInitGameServer ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnConnectionEstablished ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnReceiveHandshake ([NetworkDataMeasurement](#NetworkDataMeasurement "Go to definition"))
- OnReceiveMessage ([NetworkDataMeasurement](#NetworkDataMeasurement "Go to definition"))
- OnReceiveSnapshot ([NetworkDataMeasurement](#NetworkDataMeasurement "Go to definition"))
- OnReceiveDebugMessage ([NetworkDataMeasurement](#NetworkDataMeasurement "Go to definition"))
- OnFailedToConnect ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnDisconnectedFromServer ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.States.Chat.ChatMessageHandler** events
- OnFailedToSendChatMessage ([ChatMessageEvent](#ChatMessageEvent "Go to definition"))
- OnFailedToSendWhisper ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.States.Chat.ChatSubscribeHandler** events
- OnFailedToSubscribeToChannel ([ChatRoomDetailsEvent](#ChatRoomDetailsEvent "Go to definition"))
- OnPreSubscribeToChannel ([ChatRoomDetailsEvent](#ChatRoomDetailsEvent "Go to definition"))
- OnPreSubscribeToPartyChannel ([ChatRoomDetailsEvent](#ChatRoomDetailsEvent "Go to definition"))
- OnPreSubscribeToGuildChannel ([ChatRoomDetailsEvent](#ChatRoomDetailsEvent "Go to definition"))
- OnPartyMemberLeft ([PartyMembersEvent](#PartyMembersEvent "Go to definition"))
- OnFailedToSendChannelNotification ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnForceUnsubscribeToChannel ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnForceUnsubscribeFromPartyChannel ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnForceUnsubscribeFromGuildChannel ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnPreUnsubscribeFromChannel ([TextEvent](#TextEvent "Go to definition"))
- OnPreUnsubscribeFromPartyChannel ([TextEvent](#TextEvent "Go to definition"))


#### **Assets.States.Chat.GuildChatHandler** events
- OnFinishedFetchingGuildMessagesFirstTime ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.States.Chat.IPhotonChatService** events
- OnPhotonClientUnsubscribed ([PhotonUnubscribeEvent](#PhotonUnubscribeEvent "Go to definition"))
- OnPhotonClientGetMessages ([PhotonMultiMessageEvent](#PhotonMultiMessageEvent "Go to definition"))


#### **Assets.States.Chat.PartyChatHandler** events
- OnFinishedFetchingPartyMessagesFirstTime ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.States.Chat.PhotonChatService** events
- OnPhotonConnected ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnPhotonDisconnected ([BoolEvent](#BoolEvent "Go to definition"))
- OnPhotonUserSubscribedToOurCurrentChannel ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnPhotonUserUnsubscribedFromOurCurrentChannel ([ChatUserUnsubscribedEvent](#ChatUserUnsubscribedEvent "Go to definition"))
- OnPhotonClientSubscribed ([PhotonSubscribeEvent](#PhotonSubscribeEvent "Go to definition"))
- OnPhotonUserSubscribedToOurCurrentPartyChannel ([TextEvent](#TextEvent "Go to definition"))
- OnPhotonUserUnsubscribedFromOurCurrentPartyChannel ([ChatUserUnsubscribedEvent](#ChatUserUnsubscribedEvent "Go to definition"))
- OnPartyChannelUnsubscribed ([PhotonSubscribeEvent](#PhotonSubscribeEvent "Go to definition"))
- OnPartyChannelSubscribed ([PhotonSubscribeEvent](#PhotonSubscribeEvent "Go to definition"))
- OnPartyMessageReceived ([PhotonMultiMessageEvent](#PhotonMultiMessageEvent "Go to definition"))
- OnGuildChannelUnsubscribed ([PhotonSubscribeEvent](#PhotonSubscribeEvent "Go to definition"))
- OnGuildChannelSubscribed ([PhotonSubscribeEvent](#PhotonSubscribeEvent "Go to definition"))
- OnGuildMessageReceived ([PhotonMultiMessageEvent](#PhotonMultiMessageEvent "Go to definition"))
- OnPhotonUserSubscribedToGuildChannel ([TextEvent](#TextEvent "Go to definition"))
- OnPhotonUserUnsubscribedFromGuildChannel ([TextEvent](#TextEvent "Go to definition"))
- OnPhotonClientUnsubscribed ([PhotonUnubscribeEvent](#PhotonUnubscribeEvent "Go to definition"))
- OnPhotonClientGetMessages ([PhotonMultiMessageEvent](#PhotonMultiMessageEvent "Go to definition"))


#### **Assets.States.Components.ApplicationFocusListener** events
- OnApplicationFocused ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnApplicationUnfocused ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **Assets.States.Objects.Aimer** events
- OnEnter ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnExit ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnCancel ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnDraw ([PointEvent](#PointEvent "Go to definition"))
- OnMove ([PointEvent](#PointEvent "Go to definition"))


#### **Reader.ReaderApi** events
- OnDoneLoadingModules ([Action](#Action "Go to definition"))
- OnDoneLoadingTriggers ([Action](#Action "Go to definition"))


#### **aag.Natives.Snapshot** events
- OnReset ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnPaused ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnLogicalTickDynamic ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnDump ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnDoneReset ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnSkippedTooManyRefreshes ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnSkippedTooManyRefreshesSecondPass ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **aag.Natives.Api.MapApi** events
- OnMapLoadedFirstTime ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnMapLoaded ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **aag.Natives.Api.PlayerApi** events
- OnChatMessageReceived ([PlayerChatMessageEvent](#PlayerChatMessageEvent "Go to definition"))
- OnUnitBuilt ([PlayerBuildUnitEvent](#PlayerBuildUnitEvent "Go to definition"))
- OnUnitUpgraded ([PlayerUnitUpgradeEvent](#PlayerUnitUpgradeEvent "Go to definition"))
- OnUnitBought ([PlayerUnitProductionEvent](#PlayerUnitProductionEvent "Go to definition"))
- OnUnitAddedToTrainingQueue ([PlayerUnitProductionEvent](#PlayerUnitProductionEvent "Go to definition"))
- OnResearchLearned ([PlayerResearchEvent](#PlayerResearchEvent "Go to definition"))
- OnResearchUnlearned ([PlayerResearchEvent](#PlayerResearchEvent "Go to definition"))
- OnUnitStartsTraining ([UnitProductionEvent](#UnitProductionEvent "Go to definition"))
- OnUnitFinishesTraining ([UnitProductionEvent](#UnitProductionEvent "Go to definition"))
- OnUnitCancelsTraining ([UnitProductionEvent](#UnitProductionEvent "Go to definition"))
- OnBuildSquareBlocked ([PointEvent](#PointEvent "Go to definition"))
- OnBuildSquareRestricted ([PointEvent](#PointEvent "Go to definition"))
- OnRequirementFailed ([UnitTypeRequirementFailedEvent](#UnitTypeRequirementFailedEvent "Go to definition"))
- OnResearchRequirementFailed ([ResearchTypeRequirementFailedEvent](#ResearchTypeRequirementFailedEvent "Go to definition"))


#### **aag.Natives.Api.SquareApi** events
- OnMapFirstLoaded ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnUnitConstruction ([UnitConstructionEvent](#UnitConstructionEvent "Go to definition"))
- OnUnitConstructionFinished ([PlayerUnitConstructionEvent](#PlayerUnitConstructionEvent "Go to definition"))


#### **aag.Natives.Api.VisibilityApi** events
- PreAreaBecomesVisible ([VisibilityEvent](#VisibilityEvent "Go to definition"))
- OnAreaBecomesVisible ([VisibilityEvent](#VisibilityEvent "Go to definition"))
- PreAreaBecomesHidden ([VisibilityEvent](#VisibilityEvent "Go to definition"))
- OnAreaBecomesHidden ([VisibilityEvent](#VisibilityEvent "Go to definition"))


#### **aag.Natives.Lib.Pool** events
- OnReturned ([UnitEvent](#UnitEvent "Go to definition"))


#### **aag.Natives.Lib.Collections.ConnectionRouter** events
- OnPlayerBooted ([PlayerEvent](#PlayerEvent "Go to definition"))


#### **aag.Natives.Lib.Collections.CosmeticBuffs** events
- OnBuffAdded ([BuffAddedEvent](#BuffAddedEvent "Go to definition"))
- OnBuffRemoved ([BuffRemovedEvent](#BuffRemovedEvent "Go to definition"))


#### **aag.Natives.Lib.Collections.Garrison** events
- OnOverwritten ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnSupplierRestock ([GarrisonStockEvent](#GarrisonStockEvent "Go to definition"))
- OnRestock ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **aag.Natives.Lib.Collections.Kit** events
- OnAbilityLearned ([AbilityLearnedEvent](#AbilityLearnedEvent "Go to definition"))
- OnAbilityForgotten ([AbilityForgottenEvent](#AbilityForgottenEvent "Go to definition"))
- OnAbilityLeveledUp ([AbilityLearnedEvent](#AbilityLearnedEvent "Go to definition"))


#### **aag.Natives.Lib.Collections.LifeTimeline** events
- OnNewlyMaxedLife ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **aag.Natives.Lib.Collections.TrainingQueue** events
- OnOverwritten ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **aag.Natives.Lib.Matchmaking.Common.MatchmakerDriver** events
- OnMatchMade ([MatchmakingMatchEvent](#MatchmakingMatchEvent "Go to definition"))


#### **aag.Natives.Lib.Misc.CommandLibrary** events
- OnCommandNotFound ([TextEvent](#TextEvent "Go to definition"))


#### **aag.Natives.Lib.Misc.CountdownTimer** events
- OnExpired ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnCanceled ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnPaused ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **aag.Natives.Lib.Misc.FloorplanReader** events
- OnReadPreplacedUnit ([PreplacedUnitEvent](#PreplacedUnitEvent "Go to definition"))


#### **aag.Natives.Lib.Misc.LazyProperty** events
- onValueChanged ([IntPropertyChanged](#IntPropertyChanged "Go to definition"))


#### **aag.Natives.Lib.Misc.ServerTriggerEvents** events
- OnWaveRewards ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnEndWaveSuddenDeath ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnPostCleanupFighters ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnSpawnWave ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **aag.Natives.Lib.Misc.TestSuiteApi** events
- OnTestFinished ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **aag.Natives.Lib.Networking.Clients.DarkRiftNetworkServer** events
- OnConnected ([NetworkConnectionEvent](#NetworkConnectionEvent "Go to definition"))
- OnDisconnected ([NetworkConnectionEvent](#NetworkConnectionEvent "Go to definition"))
- OnFailedToAcquireLock ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **aag.Natives.Lib.Networking.Common.INetworkServer** events
- OnConnected ([NetworkConnectionEvent](#NetworkConnectionEvent "Go to definition"))
- OnDisconnected ([NetworkConnectionEvent](#NetworkConnectionEvent "Go to definition"))
- OnFailedToAcquireLock ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **aag.Natives.Lib.Properties.AbilityProperties** events
- OnCooldownProgress ([LongPropertyChanged](#LongPropertyChanged "Go to definition"))
- OnWindupProgress ([LongPropertyChanged](#LongPropertyChanged "Go to definition"))
- OnRecoveryProgress ([LongPropertyChanged](#LongPropertyChanged "Go to definition"))
- OnLevelChanged ([IntPropertyChanged](#IntPropertyChanged "Go to definition"))
- OnStep ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnEachSecond ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnDisabled ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnAttack ([UnitDamagedEvent](#UnitDamagedEvent "Go to definition"))
- OnAttackHit ([UnitDamagedExtendedEvent](#UnitDamagedExtendedEvent "Go to definition"))
- OnEvasionCheck ([UnitEvasionEvent](#UnitEvasionEvent "Go to definition"))
- OnDamaged ([UnitDamagedEvent](#UnitDamagedEvent "Go to definition"))
- OnKilled ([UnitEvent](#UnitEvent "Go to definition"))
- OnNearbyUnitDies ([UnitEvent](#UnitEvent "Go to definition"))
- OnAbilityRemoved ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnKill ([UnitEvent](#UnitEvent "Go to definition"))
- OnSpawnWave ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnFinishWave ([SimpleEvent](#SimpleEvent "Go to definition"))


#### **aag.Natives.Lib.Properties.PlayerProperties** events
- OnPlayerInitialized ([PlayerEvent](#PlayerEvent "Go to definition"))
- OnSetPlayerResearchLevel ([PlayerResearchEvent](#PlayerResearchEvent "Go to definition"))


#### **aag.Natives.Lib.Properties.UnitProperties** events
- OnUnitInitialized ([UnitEvent](#UnitEvent "Go to definition"))
- OnAnyUnitPropertiesLoaded ([UnitEvent](#UnitEvent "Go to definition"))
- OnAnyUnitReachedMaxMana ([UnitEvent](#UnitEvent "Go to definition"))
- OnWaypointChanged ([PointPropertyChanged](#PointPropertyChanged "Go to definition"))
- OnUnitPropertiesLoaded ([UnitPropertiesLoadedEvent](#UnitPropertiesLoadedEvent "Go to definition"))
- OnBehaviorChanged ([UnitBehaviorChanged](#UnitBehaviorChanged "Go to definition"))
- OnTotalFoodChanged ([IntPropertyChanged](#IntPropertyChanged "Go to definition"))
- OnThisInstancedUnitDies ([SimpleEvent](#SimpleEvent "Go to definition"))
- OnThisInstancedUnitMoves ([UnitEvent](#UnitEvent "Go to definition"))
- OnThisInstancedUnitSummonsPet ([UnitPetEvent](#UnitPetEvent "Go to definition"))
- OnThisInstancedUnitTick ([UnitEvent](#UnitEvent "Go to definition"))


#### **World** events
- OnWallUpdated ([WallUpdatedEvent](#WallUpdatedEvent "Go to definition"))
- OnTileTerrainCostUpdated ([TileCostUpdatedEvent](#TileCostUpdatedEvent "Go to definition"))


## Event types:
#### [AbilityForgottenEvent](#game-events "File: Natives/aag/Natives/AbilityForgottenEvent.cs, line: 5")
```c#
void AbilityForgottenEvent(string abilityType);
```
#### [AbilityLearnedEvent](#game-events "File: Natives/aag/Natives/AbilityLearnedEvent.cs, line: 6")
```c#
void AbilityLearnedEvent(AbilityProperties ability);
```
#### [Action](#game-events "System reference (https://learn.microsoft.com/en-us/dotnet/api/system.action)")
```c#
void Action<in T>(T obj);
```
#### [AimerEvent](#game-events "File: Assembly-CSharp/Assets/AimerEvent.cs, line: 6")
```c#
void AimerEvent(Aimer aimer);
```
#### [BackgroundMusicEvent](#game-events "File: Assembly-CSharp/Assets/BackgroundMusicEvent.cs, line: 6")
```c#
void BackgroundMusicEvent(AudioClip[] clips);
```
#### [BoolEvent](#game-events "File: Natives/aag/Natives/BoolEvent.cs, line: 5")
```c#
void BoolEvent(bool on);
```
#### [BuffAddedEvent](#game-events "File: Natives/aag/Natives/BuffAddedEvent.cs, line: 6")
```c#
void BuffAddedEvent(BuffProperties buff);
```
#### [BuffCreatedEvent](#game-events "File: Natives/aag/Natives/BuffCreatedEvent.cs, line: 6")
```c#
void BuffCreatedEvent(short buff, BuffInfo info);
```
#### [BuffDestroyedEvent](#game-events "File: Natives/aag/Natives/BuffDestroyedEvent.cs, line: 5")
```c#
void BuffDestroyedEvent(short buff, short unit);
```
#### [BuffRemovedEvent](#game-events "File: Natives/aag/Natives/BuffRemovedEvent.cs, line: 5")
```c#
void BuffRemovedEvent(string buffType);
```
#### [CameraFilterEvent](#game-events "File: Natives/aag/Natives/CameraFilterEvent.cs, line: 5")
```c#
void CameraFilterEvent(CameraFilters cameraFilters);
```
#### [CameraMovementEvent](#game-events "File: Assembly-CSharp/Assets/CameraMovementEvent.cs, line: 5")
```c#
void CameraMovementEvent(CameraMovementType panType, float magnitude);
```
#### [CameraRotationEvent](#game-events "File: Assembly-CSharp/Assets/CameraRotationEvent.cs, line: 5")
```c#
void CameraRotationEvent(CameraRotationType rotationType);
```
#### [CancelSearchForGameEvent](#game-events "File: Assembly-CSharp/Assets/CancelSearchForGameEvent.cs, line: 7")
```c#
void CancelSearchForGameEvent(MatchmakingCancellationReason cancellationReason, QueueType requeueType, string debugReason);
```
#### [CardUnlockEvent](#game-events "File: Assembly-CSharp/Assets/CardUnlockEvent.cs, line: 5")
```c#
void CardUnlockEvent(string itemType);
```
#### [ChangeChatRoomEvent](#game-events "File: Assembly-CSharp/Assets/ChangeChatRoomEvent.cs, line: 6")
```c#
void ChangeChatRoomEvent(ChatRoomDetails chatRoomDetails);
```
#### [ChatMessageEvent](#game-events "File: Assembly-CSharp/Assets/ChatMessageEvent.cs, line: 7")
```c#
void ChatMessageEvent(ChatMessageProperties message, ChatRoomDetails channel);
```
#### [ChatOutputEvent](#game-events "File: Natives/aag/Natives/ChatOutputEvent.cs, line: 5")
```c#
void ChatOutputEvent(string senderPlayFabId, string displayName, string identifierText, string message, bool silent, string mouseoverTooltip);
```
#### [ChatPreviewInputEvent](#game-events "File: Assembly-CSharp/Assets/ChatPreviewInputEvent.cs, line: 6")
```c#
void ChatPreviewInputEvent(View view, string input, int mode);
```
#### [ChatRoomDetailsEvent](#game-events "File: Natives/aag/Natives/ChatRoomDetailsEvent.cs, line: 6")
```c#
void ChatRoomDetailsEvent(ChatRoomDetails chatRoomDetails);
```
#### [ChatRoomSubscribersEvent](#game-events "File: Natives/aag/Natives/ChatRoomSubscribersEvent.cs, line: 6")
```c#
void ChatRoomSubscribersEvent(RefreshChatRoomSubscribersMessage m);
```
#### [ChatUserUnsubscribedEvent](#game-events "File: Assembly-CSharp/Assets/ChatUserUnsubscribedEvent.cs, line: 5")
```c#
void ChatUserUnsubscribedEvent(string playFabid, bool sendSystemMessage);
```
#### [ClientNotificationEvent](#game-events "File: Natives/aag/Natives/ClientNotificationEvent.cs, line: 6")
```c#
void ClientNotificationEvent(string header, string content, float duration, Dictionary<string, string> customStyle, Dictionary<string, string> customHeaderStyle, NotificationType notificationType);
```
#### [ConsumeItemEvent](#game-events "File: Natives/aag/Natives/ConsumeItemEvent.cs, line: 5")
```c#
void ConsumeItemEvent(string playFabId, string itemType);
```
#### [DiscordChatMessageEvent](#game-events "File: Natives/aag/Natives/DiscordChatMessageEvent.cs, line: 6")
```c#
void DiscordChatMessageEvent(DiscordChatMessage chatMessage, bool isWebhook);
```
#### [DiscordChatMessagesEvent](#game-events "File: Natives/aag/Natives/DiscordChatMessagesEvent.cs, line: 7")
```c#
void DiscordChatMessagesEvent(List<DiscordChatMessage> chatMessages);
```
#### [EffectAttachedEvent](#game-events "File: Assembly-CSharp/Assets/EffectAttachedEvent.cs, line: 7")
```c#
void EffectAttachedEvent(Unit unitState, AttachmentPoint ap, string effectType, float duration);
```
#### [EffectCreatedEvent](#game-events "File: Assembly-CSharp/Assets/EffectCreatedEvent.cs, line: 6")
```c#
void EffectCreatedEvent(short effect, SpecialEffectInfo info);
```
#### [EffectEvent](#game-events "File: Assembly-CSharp/Assets/EffectEvent.cs, line: 5")
```c#
void EffectEvent(short effect);
```
#### [EnableFullScreenEffectEvent](#game-events "File: Assembly-CSharp/Assets/EnableFullScreenEffectEvent.cs, line: 5")
```c#
void EnableFullScreenEffectEvent(FullScreenEffectType fset, bool enabled);
```
#### [FloatEvent](#game-events "File: Natives/aag/Natives/FloatEvent.cs, line: 5")
```c#
void FloatEvent(float value);
```
#### [FloatingTextCreatedEvent](#game-events "File: Assembly-CSharp/Assets/FloatingTextCreatedEvent.cs, line: 6")
```c#
void FloatingTextCreatedEvent(short floatingText, FloatingTextInfo info);
```
#### [ForceActivateUnitEvent](#game-events "File: Assembly-CSharp/Assets/ForceActivateUnitEvent.cs, line: 5")
```c#
void ForceActivateUnitEvent(short unit, bool instant, long tick, bool newUnit);
```
#### [ForceSyncUnitEvent](#game-events "File: Natives/aag/Natives/ForceSyncUnitEvent.cs, line: 6")
```c#
void ForceSyncUnitEvent(ForceSyncUnitMessage unitData);
```
#### [GameServerReadyEvent](#game-events "File: Assembly-CSharp/Assets/GameServerReadyEvent.cs, line: 6")
```c#
void GameServerReadyEvent(GameServerReadyMessage m);
```
#### [GameServerWelcomeEvent](#game-events "File: Assembly-CSharp/Assets/GameServerWelcomeEvent.cs, line: 6")
```c#
void GameServerWelcomeEvent(GameServerWelcomeMessage gameServerWelcome, ushort serverConnectionId);
```
#### [GameTextMessageEvent](#game-events "File: Assembly-CSharp/Assets/GameTextMessageEvent.cs, line: 5")
```c#
void GameTextMessageEvent(string header, string content, float duration, string image);
```
#### [GarrisonStockEvent](#game-events "File: Natives/aag/Natives/GarrisonStockEvent.cs, line: 5")
```c#
void GarrisonStockEvent(short unit, string unitType, int count);
```
#### [GetChatSubscribersEvent](#game-events "File: Assembly-CSharp/Assets/GetChatSubscribersEvent.cs, line: 6")
```c#
List<string> GetChatSubscribersEvent(string channelName);
```
#### [GetRecentlyWhisperedEvent](#game-events "File: Assembly-CSharp/Assets/GetRecentlyWhisperedEvent.cs, line: 6")
```c#
List<string> GetRecentlyWhisperedEvent();
```
#### [GlobalSoundEvent](#game-events "File: Assembly-CSharp/Assets/GlobalSoundEvent.cs, line: 6")
```c#
void GlobalSoundEvent(AudioClip clip);
```
#### [GroundClickEvent](#game-events "File: Assembly-CSharp/Assets/GroundClickEvent.cs, line: 6")
```c#
void GroundClickEvent(MouseButtonType clickType, Vector3 worldPosition);
```
#### [HeaderContentEvent](#game-events "File: Natives/aag/Natives/HeaderContentEvent.cs, line: 5")
```c#
void HeaderContentEvent(string header, string content);
```
#### [HighPriorityPointSoundEvent](#game-events "File: Assembly-CSharp/Assets/HighPriorityPointSoundEvent.cs, line: 7")
```c#
void HighPriorityPointSoundEvent(short sfx, AudioClip clip, Point point);
```
#### [HotkeyBindingEvent](#game-events "File: Assembly-CSharp/Assets/HotkeyBindingEvent.cs, line: 7")
```c#
void HotkeyBindingEvent(InputApi.Shortcut shortcut, ActionType actionType);
```
#### [HudPropertyRefreshEvent](#game-events "File: Natives/aag/Natives/HudPropertyRefreshEvent.cs, line: 5")
```c#
void HudPropertyRefreshEvent(HudProperty propertyType, int value);
```
#### [HudSectionEvent](#game-events "File: Natives/aag/Natives/HudSectionEvent.cs, line: 5")
```c#
void HudSectionEvent(HudSection section);
```
#### [HudShortcutEvent](#game-events "File: Natives/aag/Natives/HudShortcutEvent.cs, line: 5")
```c#
void HudShortcutEvent(HudShortcut shortcut);
```
#### [HudShortcutSetEvent](#game-events "File: Natives/aag/Natives/HudShortcutSetEvent.cs, line: 5")
```c#
void HudShortcutSetEvent(HudShortcut shortcut, short unit);
```
#### [HudSourceChangedEvent](#game-events "File: Natives/aag/Natives/HudSourceChangedEvent.cs, line: 5")
```c#
void HudSourceChangedEvent(HudSection section, short previousUnit, short unit);
```
#### [InGameChatMessageEvent](#game-events "File: Assembly-CSharp/Assets/InGameChatMessageEvent.cs, line: 5")
```c#
void InGameChatMessageEvent(string message, bool allChat);
```
#### [InspectAngleEvent](#game-events "File: Assembly-CSharp/Assets/InspectAngleEvent.cs, line: 6")
```c#
void InspectAngleEvent(string name, Func<Arrow> getRay, Rgb color);
```
#### [InspectLineEvent](#game-events "File: Assembly-CSharp/Assets/InspectLineEvent.cs, line: 6")
```c#
void InspectLineEvent(string name, Func<Line> getLine, Rgb color);
```
#### [InspectPositionEvent](#game-events "File: Assembly-CSharp/Assets/InspectPositionEvent.cs, line: 7")
```c#
void InspectPositionEvent(string name, Func<Vector3> getPosition, Func<string> getValue, Func<Rgb> color);
```
#### [InspectPropertyEvent](#game-events "File: Assembly-CSharp/Assets/InspectPropertyEvent.cs, line: 5")
```c#
void InspectPropertyEvent(string name, Func<string> getPropertyValue);
```
#### [InspectRectEvent](#game-events "File: Assembly-CSharp/Assets/InspectRectEvent.cs, line: 6")
```c#
void InspectRectEvent(string name, Func<Rectangle> getRect, Rgb color);
```
#### [IntEvent](#game-events "File: Natives/aag/Natives/IntEvent.cs, line: 5")
```c#
void IntEvent(int value);
```
#### [IntPropertyChanged](#game-events "File: Natives/aag/Natives/IntPropertyChanged.cs, line: 5")
```c#
void IntPropertyChanged(int old, int value);
```
#### [InventoryEvent](#game-events "File: Assembly-CSharp/Assets/InventoryEvent.cs, line: 7")
```c#
void InventoryEvent(List<ItemInstance> inventory);
```
#### [LeaveMatchmakingQueueEvent](#game-events "File: Assembly-CSharp/Assets/LeaveMatchmakingQueueEvent.cs, line: 6")
```c#
void LeaveMatchmakingQueueEvent(string partyOwner, BotDifficulty difficulty);
```
#### [LoadingScreenSubtaskEvent](#game-events "File: Natives/aag/Natives/LoadingScreenSubtaskEvent.cs, line: 5")
```c#
void LoadingScreenSubtaskEvent(string taskName, float progress);
```
#### [LobbyConnectionEvent](#game-events "File: Natives/aag/Natives/LobbyConnectionEvent.cs, line: 5")
```c#
void LobbyConnectionEvent(string ip, int port, string serverId);
```
#### [LongEvent](#game-events "File: Natives/aag/Natives/LongEvent.cs, line: 5")
```c#
void LongEvent(long value);
```
#### [LongPropertyChanged](#game-events "File: Natives/aag/Natives/LongPropertyChanged.cs, line: 5")
```c#
void LongPropertyChanged(long old, long value);
```
#### [MatchModifierEvent](#game-events "File: Natives/aag/Natives/MatchModifierEvent.cs, line: 6")
```c#
void MatchModifierEvent(MatchModifier matchModifier);
```
#### [MatchModifiersEvent](#game-events "File: Natives/aag/Natives/MatchModifiersEvent.cs, line: 7")
```c#
void MatchModifiersEvent(List<MatchModifier> matchModifiers);
```
#### [MatchmadeGameRequestedEvent](#game-events "File: Natives/aag/Natives/MatchmadeGameRequestedEvent.cs, line: 6")
```c#
void MatchmadeGameRequestedEvent(QueueType queueType, float estimatedTime, string ticketId, bool isTicketCreator);
```
#### [MatchmakingCanceledEvent](#game-events "File: Natives/aag/Natives/MatchmakingCanceledEvent.cs, line: 6")
```c#
void MatchmakingCanceledEvent(MatchmakingRequestCanceledMessage message);
```
#### [MatchmakingFinishedEvent](#game-events "File: Assembly-CSharp/Assets/MatchmakingFinishedEvent.cs, line: 6")
```c#
void MatchmakingFinishedEvent(MatchmakingFinishedType finishedType);
```
#### [MatchmakingForbiddenEvent](#game-events "File: Natives/aag/Natives/MatchmakingForbiddenEvent.cs, line: 6")
```c#
void MatchmakingForbiddenEvent(string playFabId, MatchmakingForbiddenMessage message);
```
#### [MatchmakingMatchCanceledEvent](#game-events "File: Assembly-CSharp/Assets/MatchmakingMatchCanceledEvent.cs, line: 7")
```c#
void MatchmakingMatchCanceledEvent(MatchmakingSearchParameters search, GetMatchmakingTicketResult result);
```
#### [MatchmakingMatchErrorEvent](#game-events "File: Assembly-CSharp/Assets/MatchmakingMatchErrorEvent.cs, line: 7")
```c#
void MatchmakingMatchErrorEvent(MatchmakingSearchParameters search, PlayFabError error);
```
#### [MatchmakingMatchEvent](#game-events "File: Natives/aag/Natives/MatchmakingMatchEvent.cs, line: 6")
```c#
void MatchmakingMatchEvent(Match match);
```
#### [MatchmakingMatchFoundDetailsEvent](#game-events "File: Assembly-CSharp/Assets/MatchmakingMatchFoundDetailsEvent.cs, line: 6")
```c#
void MatchmakingMatchFoundDetailsEvent(MatchmakingSearchParameters search, string matchId, string queueName);
```
#### [MatchmakingMatchFoundEvent](#game-events "File: Assembly-CSharp/Assets/MatchmakingMatchFoundEvent.cs, line: 7")
```c#
void MatchmakingMatchFoundEvent(MatchmakingSearchParameters search, GetMatchmakingTicketResult result);
```
#### [MatchmakingMatchHeartbeatEvent](#game-events "File: Assembly-CSharp/Assets/MatchmakingMatchHeartbeatEvent.cs, line: 7")
```c#
void MatchmakingMatchHeartbeatEvent(MatchmakingSearchParameters search, GetMatchmakingTicketResult result);
```
#### [MatchmakingMatchServerFoundEvent](#game-events "File: Assembly-CSharp/Assets/MatchmakingMatchServerFoundEvent.cs, line: 7")
```c#
void MatchmakingMatchServerFoundEvent(MatchmakingSearchParameters search, GetMatchResult result);
```
#### [MatchmakingServerDetailsFoundEvent](#game-events "File: Assembly-CSharp/Assets/MatchmakingServerDetailsFoundEvent.cs, line: 5")
```c#
void MatchmakingServerDetailsFoundEvent(string ip, int port);
```
#### [MatchmakingStartedEvent](#game-events "File: Assembly-CSharp/Assets/MatchmakingStartedEvent.cs, line: 6")
```c#
void MatchmakingStartedEvent(MatchmakingSearchParameters search);
```
#### [MicrotransactionPaymentEvent](#game-events "File: Assembly-CSharp/Assets/MicrotransactionPaymentEvent.cs, line: 5")
```c#
void MicrotransactionPaymentEvent(PaymentProcessor paymentProcessor, string orderId, bool authorized);
```
#### [MissileCreatedEvent](#game-events "File: Assembly-CSharp/Assets/MissileCreatedEvent.cs, line: 6")
```c#
void MissileCreatedEvent(short missile, MissileInfo info);
```
#### [MissileDestroyedEvent](#game-events "File: Assembly-CSharp/Assets/MissileDestroyedEvent.cs, line: 5")
```c#
void MissileDestroyedEvent(short missile);
```
#### [ModelCreatedEvent](#game-events "File: Assembly-CSharp/Assets/ModelCreatedEvent.cs, line: 7")
```c#
void ModelCreatedEvent(Unit unitState, GameObject model, string unitType);
```
#### [ModelDestroyedEvent](#game-events "File: Assembly-CSharp/Assets/ModelDestroyedEvent.cs, line: 6")
```c#
void ModelDestroyedEvent(Unit unitState);
```
#### [MonumentAssignmentEvent](#game-events "File: Natives/aag/Natives/MonumentAssignmentEvent.cs, line: 6")
```c#
void MonumentAssignmentEvent(string itemType, List<int> monumentSlots);
```
#### [NetworkConnectionEvent](#game-events "File: Natives/aag/Natives/NetworkConnectionEvent.cs, line: 5")
```c#
void NetworkConnectionEvent(ushort connectionId, string ip, string port);
```
#### [NetworkDataMeasurement](#game-events "File: Natives/aag/Natives/NetworkDataMeasurement.cs, line: 5")
```c#
void NetworkDataMeasurement(ushort sender, ushort subject, long size);
```
#### [OnOkPopupWithCallbackEvent](#game-events "File: Assembly-CSharp/Assets/OnOkPopupWithCallbackEvent.cs, line: 5")
```c#
void OnOkPopupWithCallbackEvent(string header, string description, Action action);
```
#### [PartyMemberMatchFoundEvent](#game-events "File: Assembly-CSharp/Assets/PartyMemberMatchFoundEvent.cs, line: 5")
```c#
void PartyMemberMatchFoundEvent(string matchId, string queueName);
```
#### [PartyMembersEvent](#game-events "File: Natives/aag/Natives/PartyMembersEvent.cs, line: 6")
```c#
void PartyMembersEvent(List<string> playFabIds);
```
#### [PartyMembersUpdateEvent](#game-events "File: Natives/aag/Natives/PartyMembersUpdateEvent.cs, line: 6")
```c#
void PartyMembersUpdateEvent(List<string> playFabIds, bool autoJoin, PartyOperationType operationType);
```
#### [PhotonMultiMessageEvent](#game-events "File: Natives/aag/Natives/PhotonMultiMessageEvent.cs, line: 5")
```c#
void PhotonMultiMessageEvent(string channelName, string[] senderPlayFabIds, object[] messages);
```
#### [PhotonSubscribeEvent](#game-events "File: Natives/aag/Natives/PhotonSubscribeEvent.cs, line: 5")
```c#
void PhotonSubscribeEvent(string channelName);
```
#### [PhotonUnubscribeEvent](#game-events "File: Natives/aag/Natives/PhotonUnubscribeEvent.cs, line: 5")
```c#
void PhotonUnubscribeEvent(string channelName);
```
#### [PlayerBuildUnitEvent](#game-events "File: Natives/aag/Natives/PlayerBuildUnitEvent.cs, line: 6")
```c#
void PlayerBuildUnitEvent(ushort player, string unitType, Point point, AngleValue facing);
```
#### [PlayerChatMessageEvent](#game-events "File: Natives/aag/Natives/PlayerChatMessageEvent.cs, line: 6")
```c#
void PlayerChatMessageEvent(ushort player, ChatMessage message);
```
#### [PlayerEvent](#game-events "File: Natives/aag/Natives/PlayerEvent.cs, line: 5")
```c#
void PlayerEvent(ushort player);
```
#### [PlayerGameChatMessageEvent](#game-events "File: Natives/aag/Natives/PlayerGameChatMessageEvent.cs, line: 6")
```c#
void PlayerGameChatMessageEvent(ushort player, ChatMessage message, bool voluntary);
```
#### [PlayerPingChooserEvent](#game-events "File: Natives/aag/Natives/PlayerPingChooserEvent.cs, line: 6")
```c#
void PlayerPingChooserEvent(bool enabled, Point point, bool mini);
```
#### [PlayerPingEvent](#game-events "File: Natives/aag/Natives/PlayerPingEvent.cs, line: 6")
```c#
void PlayerPingEvent(ushort player, PingType pingType, Point point);
```
#### [PlayerResearchEvent](#game-events "File: Natives/aag/Natives/PlayerResearchEvent.cs, line: 5")
```c#
void PlayerResearchEvent(ushort player, string researchType, int level, bool forced);
```
#### [PlayerTextEvent](#game-events "File: Natives/aag/Natives/PlayerTextEvent.cs, line: 5")
```c#
void PlayerTextEvent(ushort player, string text);
```
#### [PlayerUnitConstructionEvent](#game-events "File: Natives/aag/Natives/PlayerUnitConstructionEvent.cs, line: 6")
```c#
void PlayerUnitConstructionEvent(ushort player, short unit, Point point);
```
#### [PlayerUnitProductionEvent](#game-events "File: Natives/aag/Natives/PlayerUnitProductionEvent.cs, line: 5")
```c#
void PlayerUnitProductionEvent(ushort player, short unit, string unitType);
```
#### [PlayerUnitResearchEvent](#game-events "File: Natives/aag/Natives/PlayerUnitResearchEvent.cs, line: 5")
```c#
void PlayerUnitResearchEvent(ushort player, short unit, string researchType);
```
#### [PlayerUnitUpgradeEvent](#game-events "File: Natives/aag/Natives/PlayerUnitUpgradeEvent.cs, line: 5")
```c#
void PlayerUnitUpgradeEvent(ushort player, short unit, string unitType, string sourceUnitType);
```
#### [PointEvent](#game-events "File: Natives/aag/Natives/PointEvent.cs, line: 6")
```c#
void PointEvent(Point point);
```
#### [PointPropertyChanged](#game-events "File: Natives/aag/Natives/PointPropertyChanged.cs, line: 6")
```c#
void PointPropertyChanged(Point old, Point value);
```
#### [PointSoundEvent](#game-events "File: Assembly-CSharp/Assets/PointSoundEvent.cs, line: 7")
```c#
void PointSoundEvent(short sfx, AudioClip clip, Point point, int priority, short sourceUnit);
```
#### [PostGameBuildsPopertiesEvent](#game-events "File: Natives/aag/Natives/PostGameBuildsPopertiesEvent.cs, line: 6")
```c#
void PostGameBuildsPopertiesEvent(PostGameBuildsProperties properties);
```
#### [PostGameGraphsPropertiesEvent](#game-events "File: Natives/aag/Natives/PostGameGraphsPropertiesEvent.cs, line: 6")
```c#
void PostGameGraphsPropertiesEvent(PostGameGraphsProperties properties);
```
#### [PostGameStatsPropertiesEvent](#game-events "File: Natives/aag/Natives/PostGameStatsPropertiesEvent.cs, line: 6")
```c#
void PostGameStatsPropertiesEvent(PostGameStatsProperties properties);
```
#### [PostGameWavesPropertiesEvent](#game-events "File: Natives/aag/Natives/PostGameWavesPropertiesEvent.cs, line: 7")
```c#
void PostGameWavesPropertiesEvent(List<PostGameWaveProperties> properties);
```
#### [PreplacedUnitEvent](#game-events "File: Natives/aag/Natives/PreplacedUnitEvent.cs, line: 6")
```c#
void PreplacedUnitEvent(FloorplanUnitDataObject dataObject);
```
#### [QuaternionEvent](#game-events "File: Assembly-CSharp/Assets/QuaternionEvent.cs, line: 6")
```c#
void QuaternionEvent(Quaternion rotation);
```
#### [ReadyForMatchmakingV2Event](#game-events "File: Assembly-CSharp/Assets/ReadyForMatchmakingV2Event.cs, line: 6")
```c#
void ReadyForMatchmakingV2Event(QueueType queueType);
```
#### [ReceiveSteamWhisperEvent](#game-events "File: Assembly-CSharp/Assets/ReceiveSteamWhisperEvent.cs, line: 6")
```c#
void ReceiveSteamWhisperEvent(ChatMessageProperties message, string playFabId);
```
#### [RefreshActionsEvent](#game-events "File: Assembly-CSharp/Assets/RefreshActionsEvent.cs, line: 8")
```c#
void RefreshActionsEvent(HudSection section, short unit, List<string> buildableUnitTypes, List<string> upgradableUnitTypes, List<string> sellableUnitTypes, List<string> trainableUnitTypes, List<string> learnableResearchTypes, IList<AbilityProperties> abilities);
```
#### [RefreshCustomGameRoomsEvent](#game-events "File: Assembly-CSharp/Assets/RefreshCustomGameRoomsEvent.cs, line: 7")
```c#
void RefreshCustomGameRoomsEvent(List<CustomGameRoomProperties> rooms);
```
#### [RefreshLoadingStickerExtrasEvent](#game-events "File: Assembly-CSharp/Assets/RefreshLoadingStickerExtrasEvent.cs, line: 6")
```c#
void RefreshLoadingStickerExtrasEvent(RefreshLoadingStickerExtrasMessage m);
```
#### [RefreshMinimapStatsEvent](#game-events "File: Assembly-CSharp/Assets/RefreshMinimapStatsEvent.cs, line: 5")
```c#
void RefreshMinimapStatsEvent(float workers, int income, int value);
```
#### [RefreshProfileEvent](#game-events "File: Assembly-CSharp/Assets/RefreshProfileEvent.cs, line: 5")
```c#
void RefreshProfileEvent(string playFabId, bool forceRefresh);
```
#### [RefreshScoreboardEvent](#game-events "File: Assembly-CSharp/Assets/RefreshScoreboardEvent.cs, line: 5")
```c#
void RefreshScoreboardEvent(ushort player, string value);
```
#### [RefreshStickerEvent](#game-events "File: Assembly-CSharp/Assets/RefreshStickerEvent.cs, line: 6")
```c#
void RefreshStickerEvent(LoadingStickerProperties loadingStickerProperties);
```
#### [RefreshStickerLoadingProgressEvent](#game-events "File: Assembly-CSharp/Assets/RefreshStickerLoadingProgressEvent.cs, line: 5")
```c#
void RefreshStickerLoadingProgressEvent(ushort player, float progress);
```
#### [RenderChatRoomChatMessageEvent](#game-events "File: Assembly-CSharp/Assets/RenderChatRoomChatMessageEvent.cs, line: 6")
```c#
void RenderChatRoomChatMessageEvent(ChatRoomChatMessage m, string displayName, bool silent);
```
#### [RendererEvent](#game-events "File: Assembly-CSharp/Assets/RendererEvent.cs, line: 6")
```c#
void RendererEvent(Renderer r);
```
#### [ResearchTypeRequirementFailedEvent](#game-events "File: Natives/aag/Natives/ResearchTypeRequirementFailedEvent.cs, line: 5")
```c#
void ResearchTypeRequirementFailedEvent(string researchType, ActionRequirement requirement, string parameter);
```
#### [ScoreboardBottomBoxEvent](#game-events "File: Assembly-CSharp/Assets/ScoreboardBottomBoxEvent.cs, line: 5")
```c#
void ScoreboardBottomBoxEvent(ushort player, int index);
```
#### [ScoreboardBottomBoxValueEvent](#game-events "File: Assembly-CSharp/Assets/ScoreboardBottomBoxValueEvent.cs, line: 5")
```c#
void ScoreboardBottomBoxValueEvent(ushort player, int index, string value);
```
#### [ScoreboardDataChangedEvent](#game-events "File: Assembly-CSharp/Assets/ScoreboardDataChangedEvent.cs, line: 5")
```c#
void ScoreboardDataChangedEvent(bool liteRefreshOnly);
```
#### [ScoreboardGridEvent](#game-events "File: Assembly-CSharp/Assets/ScoreboardGridEvent.cs, line: 5")
```c#
void ScoreboardGridEvent(ushort player, int x, int y);
```
#### [ScoreboardGridIdValueEvent](#game-events "File: Assembly-CSharp/Assets/ScoreboardGridIdValueEvent.cs, line: 5")
```c#
void ScoreboardGridIdValueEvent(ushort player, int x, int y, short unitId, string unitType);
```
#### [ScoreboardGridValueEvent](#game-events "File: Assembly-CSharp/Assets/ScoreboardGridValueEvent.cs, line: 5")
```c#
void ScoreboardGridValueEvent(ushort player, int x, int y, string value);
```
#### [ScreenClickEvent](#game-events "File: Assembly-CSharp/Assets/ScreenClickEvent.cs, line: 6")
```c#
void ScreenClickEvent(MouseButtonType clickType, Vector3 screenPosition);
```
#### [SearchForGameEvent](#game-events "File: Assembly-CSharp/Assets/SearchForGameEvent.cs, line: 6")
```c#
void SearchForGameEvent(QueueType mode, SearchForGameSource source);
```
#### [SendChatWhisperEvent](#game-events "File: Assembly-CSharp/Assets/SendChatWhisperEvent.cs, line: 5")
```c#
void SendChatWhisperEvent(string displayName, string message, bool isSystemMessage);
```
#### [SendInGameChatMessageEvent](#game-events "File: Assembly-CSharp/Assets/SendInGameChatMessageEvent.cs, line: 6")
```c#
void SendInGameChatMessageEvent(string message, bool allChat, ChatMessageType messageType, bool involuntary);
```
#### [SetOptionEnabledEvent](#game-events "File: Assembly-CSharp/Assets/SetOptionEnabledEvent.cs, line: 5")
```c#
void SetOptionEnabledEvent(string field, bool enabled);
```
#### [SetOptionValueEvent](#game-events "File: Assembly-CSharp/Assets/SetOptionValueEvent.cs, line: 5")
```c#
void SetOptionValueEvent(string field, string value);
```
#### [SetRichPresenceEvent](#game-events "File: Assembly-CSharp/Assets/SetRichPresenceEvent.cs, line: 5")
```c#
void SetRichPresenceEvent(string key, string value);
```
#### [SetWaveTimerTickEvent](#game-events "File: Natives/aag/Natives/SetWaveTimerTickEvent.cs, line: 5")
```c#
void SetWaveTimerTickEvent(long endTick, bool isPaused);
```
#### [ShadowQualityEvent](#game-events "File: Assembly-CSharp/Assets/ShadowQualityEvent.cs, line: 5")
```c#
void ShadowQualityEvent(ShadowQuality lightShadow);
```
#### [SimpleEvent](#game-events "File: Natives/aag/Natives/SimpleEvent.cs, line: 5")
```c#
void SimpleEvent();
```
#### [SoundLayerVolumeEvent](#game-events "File: Assembly-CSharp/Assets/SoundLayerVolumeEvent.cs, line: 5")
```c#
void SoundLayerVolumeEvent(SoundLayer soundLayer, float volume);
```
#### [SpecialThemeEvent](#game-events "File: Assembly-CSharp/Assets/SpecialThemeEvent.cs, line: 6")
```c#
void SpecialThemeEvent(AudioClip[] clips, float fadeInTime);
```
#### [SteamIdEvent](#game-events "File: Natives/aag/Natives/SteamIdEvent.cs, line: 5")
```c#
void SteamIdEvent(ulong value);
```
#### [SystemChatMessageEvent](#game-events "File: Assembly-CSharp/Assets/SystemChatMessageEvent.cs, line: 5")
```c#
void SystemChatMessageEvent(string message, string channelName);
```
#### [TextBoolEvent](#game-events "File: Natives/aag/Natives/TextBoolEvent.cs, line: 5")
```c#
void TextBoolEvent(string text, bool flag);
```
#### [TextEvent](#game-events "File: Natives/aag/Natives/TextEvent.cs, line: 5")
```c#
void TextEvent(string text);
```
#### [TileCostUpdatedEvent](#game-events "File: Pathing/TileCostUpdatedEvent.cs, line: 6")
```c#
void TileCostUpdatedEvent(IntVector2 xy, byte old, byte value);
```
#### [ToggleEvent](#game-events "File: Natives/aag/Natives/ToggleEvent.cs, line: 5")
```c#
void ToggleEvent(bool on);
```
#### [TutorialArrowTextEvent](#game-events "File: Assembly-CSharp/Assets/TutorialArrowTextEvent.cs, line: 7")
```c#
void TutorialArrowTextEvent(ArrowTextProperties properties, CreateTutorialArrowTextMessage message);
```
#### [UISoundEvent](#game-events "File: Natives/aag/Natives/UISoundEvent.cs, line: 5")
```c#
void UISoundEvent(string sfxPath, bool announcer);
```
#### [UnitAnimationEvent](#game-events "File: Assembly-CSharp/Assets/UnitAnimationEvent.cs, line: 6")
```c#
void UnitAnimationEvent(short unit, AnimationType animType);
```
#### [UnitBehaviorChanged](#game-events "File: Natives/aag/Natives/UnitBehaviorChanged.cs, line: 5")
```c#
void UnitBehaviorChanged(BehaviorState old, BehaviorState value);
```
#### [UnitBoolEvent](#game-events "File: Natives/aag/Natives/UnitBoolEvent.cs, line: 5")
```c#
void UnitBoolEvent(short unit, bool value);
```
#### [UnitConstructionEvent](#game-events "File: Natives/aag/Natives/UnitConstructionEvent.cs, line: 6")
```c#
void UnitConstructionEvent(short unit, Point point, string unitType, ushort player);
```
#### [UnitDamagedEvent](#game-events "File: Natives/aag/Natives/UnitDamagedEvent.cs, line: 6")
```c#
void UnitDamagedEvent(short triggeringUnit, Damage damage);
```
#### [UnitDamagedExtendedEvent](#game-events "File: Natives/aag/Natives/UnitDamagedExtendedEvent.cs, line: 6")
```c#
void UnitDamagedExtendedEvent(short triggeringUnit, Damage actualDamage, Damage damageBeforeReduction);
```
#### [UnitEvasionEvent](#game-events "File: Natives/aag/Natives/UnitEvasionEvent.cs, line: 6")
```c#
bool UnitEvasionEvent(short unit, Damage actualDamage, Damage damageBeforeReduction);
```
#### [UnitEvent](#game-events "File: Natives/aag/Natives/UnitEvent.cs, line: 5")
```c#
void UnitEvent(short unit);
```
#### [UnitFloatEvent](#game-events "File: Natives/aag/Natives/UnitFloatEvent.cs, line: 5")
```c#
void UnitFloatEvent(short unit, float value);
```
#### [UnitKilledBountyEvent](#game-events "File: Natives/aag/Natives/UnitKilledBountyEvent.cs, line: 5")
```c#
void UnitKilledBountyEvent(short unit, short killer, int bounty, ushort bountyReceiver);
```
#### [UnitListOrderEvent](#game-events "File: Natives/aag/Natives/UnitListOrderEvent.cs, line: 7")
```c#
void UnitListOrderEvent(List<short> units, OrderStrings order);
```
#### [UnitModelCreatedEvent](#game-events "File: Assembly-CSharp/Assets/UnitModelCreatedEvent.cs, line: 6")
```c#
void UnitModelCreatedEvent(short unit, GameObject go);
```
#### [UnitOrderEvent](#game-events "File: Natives/aag/Natives/UnitOrderEvent.cs, line: 6")
```c#
void UnitOrderEvent(short unit, OrderStrings order);
```
#### [UnitPetEvent](#game-events "File: Natives/aag/Natives/UnitPetEvent.cs, line: 5")
```c#
void UnitPetEvent(short unit, short pet);
```
#### [UnitProductionEvent](#game-events "File: Natives/aag/Natives/UnitProductionEvent.cs, line: 5")
```c#
void UnitProductionEvent(short unit, string unitType);
```
#### [UnitPropertiesLoadedEvent](#game-events "File: Natives/aag/Natives/UnitPropertiesLoadedEvent.cs, line: 5")
```c#
void UnitPropertiesLoadedEvent(string unitType, bool isBuilding);
```
#### [UnitSetPositionEvent](#game-events "File: Natives/aag/Natives/UnitSetPositionEvent.cs, line: 6")
```c#
void UnitSetPositionEvent(short unit, Point old, Point value);
```
#### [UnitSoundEvent](#game-events "File: Assembly-CSharp/Assets/UnitSoundEvent.cs, line: 6")
```c#
void UnitSoundEvent(AudioClip clip, short unit);
```
#### [UnitStateEvent](#game-events "File: Assembly-CSharp/Assets/UnitStateEvent.cs, line: 6")
```c#
void UnitStateEvent(Unit unitState, string unitType);
```
#### [UnitTextEvent](#game-events "File: Natives/aag/Natives/UnitTextEvent.cs, line: 5")
```c#
void UnitTextEvent(short unit, string text);
```
#### [UnitTimeEvent](#game-events "File: Natives/aag/Natives/UnitTimeEvent.cs, line: 5")
```c#
void UnitTimeEvent(short unit, long tick);
```
#### [UnitTypeRequirementFailedEvent](#game-events "File: Natives/aag/Natives/UnitTypeRequirementFailedEvent.cs, line: 5")
```c#
void UnitTypeRequirementFailedEvent(string unitType, ActionRequirement requirement, string parameter);
```
#### [UnitWhatSoundEvent](#game-events "File: Assembly-CSharp/Assets/UnitWhatSoundEvent.cs, line: 5")
```c#
void UnitWhatSoundEvent(short unit, string unitType);
```
#### [UpdateSlotStatusDetailsEvent](#game-events "File: Assembly-CSharp/Assets/UpdateSlotStatusDetailsEvent.cs, line: 5")
```c#
void UpdateSlotStatusDetailsEvent(ushort player, string status, string displayName, string avatar, int profileLevel, int rating);
```
#### [UpdateSlotStatusEvent](#game-events "File: Assembly-CSharp/Assets/UpdateSlotStatusEvent.cs, line: 5")
```c#
void UpdateSlotStatusEvent(ushort player, string status);
```
#### [UserEvent](#game-events "File: Natives/aag/Natives/UserEvent.cs, line: 5")
```c#
void UserEvent(string playFabId);
```
#### [Vector2Event](#game-events "File: Assembly-CSharp/Assets/Vector2Event.cs, line: 6")
```c#
void Vector2Event(Vector2 pos);
```
#### [Vector3Event](#game-events "File: Assembly-CSharp/Assets/Vector3Event.cs, line: 6")
```c#
void Vector3Event(Vector3 pos);
```
#### [ViewEvent](#game-events "File: Assembly-CSharp/Assets/ViewEvent.cs, line: 6")
```c#
void ViewEvent(View view);
```
#### [VisibilityEvent](#game-events "File: Natives/aag/Natives/VisibilityEvent.cs, line: 6")
```c#
void VisibilityEvent(ushort player, VisibilityShape rect);
```
#### [WallUpdatedEvent](#game-events "File: Pathing/WallUpdatedEvent.cs, line: 6")
```c#
void WallUpdatedEvent(IntVector2 xy);
```
#### [WaveTimerEvent](#game-events "File: Assembly-CSharp/Assets/WaveTimerEvent.cs, line: 5")
```c#
void WaveTimerEvent(float time, float maxTime, string image, string text, string subText, string doneText, string doneSubText);
```
