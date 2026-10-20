# Outgoing network messages

One event per message the client sends; names follow the game's message classes.

Generated from [catalog/events.json](https://github.com/LegionTD2-Modding/ProLeak/blob/main/catalog/events.json) by [tools/gen_events_doc.py](https://github.com/LegionTD2-Modding/ProLeak/blob/main/tools/gen_events_doc.py).

<details>
<summary>Contents (134 sections)</summary>

- [net.out.AbilityCommandMessage](#netoutabilitycommandmessage)
- [net.out.AcceptInviteToGuildMessage](#netoutacceptinvitetoguildmessage)
- [net.out.AcceptPartyInviteMessage](#netoutacceptpartyinvitemessage)
- [net.out.AckServerTimeMessage](#netoutackservertimemessage)
- [net.out.AuthenticateAsGameServerMessage](#netoutauthenticateasgameservermessage)
- [net.out.AuthenticateSessionTicketMessage](#netoutauthenticatesessionticketmessage)
- [net.out.AvailableForQuickMatchMessage](#netoutavailableforquickmatchmessage)
- [net.out.BrowseGuildsSearchByAbbreviationMessage](#netoutbrowseguildssearchbyabbreviationmessage)
- [net.out.BuildMessage](#netoutbuildmessage)
- [net.out.CancelMatchmakingRequestMessage](#netoutcancelmatchmakingrequestmessage)
- [net.out.CancelTrainMessage](#netoutcanceltrainmessage)
- [net.out.CastInboxVoteMessage](#netoutcastinboxvotemessage)
- [net.out.ChatRoomCommandMessage](#netoutchatroomcommandmessage)
- [net.out.ChooseExtraGoldVariantMessage](#netoutchooseextragoldvariantmessage)
- [net.out.ChooseInitialExperienceLevelMessage](#netoutchooseinitialexperiencelevelmessage)
- [net.out.ChooseMastermindVariantMessage](#netoutchoosemastermindvariantmessage)
- [net.out.ChooseMissionMessage](#netoutchoosemissionmessage)
- [net.out.ChoosePowerupMessage](#netoutchoosepowerupmessage)
- [net.out.ClaimQuestMessage](#netoutclaimquestmessage)
- [net.out.ClientConnectedToLoginMessage](#netoutclientconnectedtologinmessage)
- [net.out.ClientLoginHandshakeMessage](#netoutclientloginhandshakemessage)
- [net.out.ClientTimeSyncedGameLoadMessage](#netoutclienttimesyncedgameloadmessage)
- [net.out.ClientToServerKeepAliveMessage](#netoutclienttoserverkeepalivemessage)
- [net.out.CollectMasteryRewardMessage](#netoutcollectmasteryrewardmessage)
- [net.out.CollectPiggybankMessage](#netoutcollectpiggybankmessage)
- [net.out.ConsumeItemMessage](#netoutconsumeitemmessage)
- [net.out.ConvertItemToEssenceMessage](#netoutconvertitemtoessencemessage)
- [net.out.DoneLoadingGameMessage](#netoutdoneloadinggamemessage)
- [net.out.EquipItemViaPassMessage](#netoutequipitemviapassmessage)
- [net.out.FinishedLoadingScreenMessage](#netoutfinishedloadingscreenmessage)
- [net.out.ForceRefreshAnotherPlayerInbox](#netoutforcerefreshanotherplayerinbox)
- [net.out.ForwardedCreatePartyMessage](#netoutforwardedcreatepartymessage)
- [net.out.ForwardedEnteredOrLeftMatchmakingV2Message](#netoutforwardedenteredorleftmatchmakingv2message)
- [net.out.ForwardedJoinPartyMessage](#netoutforwardedjoinpartymessage)
- [net.out.ForwardedLeavePartyMessage](#netoutforwardedleavepartymessage)
- [net.out.GameServerWelcomeMessage](#netoutgameserverwelcomemessage)
- [net.out.GiftAFriendMessage](#netoutgiftafriendmessage)
- [net.out.GiftPEMessage](#netoutgiftpemessage)
- [net.out.GuildClientActionMessage](#netoutguildclientactionmessage)
- [net.out.HireMessage](#netouthiremessage)
- [net.out.InQueueRequestMessage](#netoutinqueuerequestmessage)
- [net.out.InitMessage](#netoutinitmessage)
- [net.out.KickFromPartyMessage](#netoutkickfrompartymessage)
- [net.out.LeavePartyMessage](#netoutleavepartymessage)
- [net.out.LendMoneyMessage](#netoutlendmoneymessage)
- [net.out.LoadSavedTowerBuildMessage](#netoutloadsavedtowerbuildmessage)
- [net.out.LobbyReadyMessage](#netoutlobbyreadymessage)
- [net.out.LogToServerMessage](#netoutlogtoservermessage)
- [net.out.MatchFoundActionPropagationMessage](#netoutmatchfoundactionpropagationmessage)
- [net.out.OkLetsDualBuildMessage](#netoutokletsdualbuildmessage)
- [net.out.PartyMemberMatchFoundMessage](#netoutpartymembermatchfoundmessage)
- [net.out.PowerSendMessage](#netoutpowersendmessage)
- [net.out.QueueActionMessage](#netoutqueueactionmessage)
- [net.out.ReadyForQuickMatchMessage](#netoutreadyforquickmatchmessage)
- [net.out.RefreshAreaOfInterestMessage](#netoutrefreshareaofinterestmessage)
- [net.out.RefreshAutosendEnabledMessage](#netoutrefreshautosendenabledmessage)
- [net.out.RefreshBuildCursorMessage](#netoutrefreshbuildcursormessage)
- [net.out.RejectInviteToPartyMessage](#netoutrejectinvitetopartymessage)
- [net.out.RequestAcceptPartyInviteMessage](#netoutrequestacceptpartyinvitemessage)
- [net.out.RequestAutomaticItemUnlockMessage](#netoutrequestautomaticitemunlockmessage)
- [net.out.RequestAvatarMessage](#netoutrequestavatarmessage)
- [net.out.RequestBackendDataMessage](#netoutrequestbackenddatamessage)
- [net.out.RequestChatRoomSubscribersMessage](#netoutrequestchatroomsubscribersmessage)
- [net.out.RequestClassicInHouseGameServerMessage](#netoutrequestclassicinhousegameservermessage)
- [net.out.RequestCustomGameRoomMessage](#netoutrequestcustomgameroommessage)
- [net.out.RequestCustomGameServerMessage](#netoutrequestcustomgameservermessage)
- [net.out.RequestDiscordChatHistory](#netoutrequestdiscordchathistory)
- [net.out.RequestDisplayNameMessage](#netoutrequestdisplaynamemessage)
- [net.out.RequestGameServerWelcomeMessage](#netoutrequestgameserverwelcomemessage)
- [net.out.RequestGuildUpdateMessage](#netoutrequestguildupdatemessage)
- [net.out.RequestLinkedAccountsMessage](#netoutrequestlinkedaccountsmessage)
- [net.out.RequestLiveGamesMessage](#netoutrequestlivegamesmessage)
- [net.out.RequestLoadingProgressesMessage](#netoutrequestloadingprogressesmessage)
- [net.out.RequestLobbyCallbackMessage](#netoutrequestlobbycallbackmessage)
- [net.out.RequestMapFileMessage](#netoutrequestmapfilemessage)
- [net.out.RequestMatchmadeGameServerMessage](#netoutrequestmatchmadegameservermessage)
- [net.out.RequestMatchmakingRadarUpdateMessage](#netoutrequestmatchmakingradarupdatemessage)
- [net.out.RequestMatchmakingTweakMessage](#netoutrequestmatchmakingtweakmessage)
- [net.out.RequestMatchmakingV2Message](#netoutrequestmatchmakingv2message)
- [net.out.RequestOpeningsLeaderboardMessage](#netoutrequestopeningsleaderboardmessage)
- [net.out.RequestOpeningsMatchHistoryMessage](#netoutrequestopeningsmatchhistorymessage)
- [net.out.RequestPlayVsAIGameServerMessage](#netoutrequestplayvsaigameservermessage)
- [net.out.RequestRefreshGameCoachTipMessage](#netoutrequestrefreshgamecoachtipmessage)
- [net.out.RequestReportPlayerMessage](#netoutrequestreportplayermessage)
- [net.out.RequestSteamIdMessage](#netoutrequeststeamidmessage)
- [net.out.RequestSyncUnitMessage](#netoutrequestsyncunitmessage)
- [net.out.RequestTaglineMessage](#netoutrequesttaglinemessage)
- [net.out.RequestTwitchMessage](#netoutrequesttwitchmessage)
- [net.out.RerollQuestMessage](#netoutrerollquestmessage)
- [net.out.ResearchMessage](#netoutresearchmessage)
- [net.out.SelectMessage](#netoutselectmessage)
- [net.out.SelfMatchFoundActionMessage](#netoutselfmatchfoundactionmessage)
- [net.out.SendBotCommandMessage](#netoutsendbotcommandmessage)
- [net.out.SendChatRoomChatMessage](#netoutsendchatroomchatmessage)
- [net.out.SendDiscordChatMessage](#netoutsenddiscordchatmessage)
- [net.out.SendEmoteMessage](#netoutsendemotemessage)
- [net.out.SendEnableDoubleDownMessage](#netoutsendenabledoubledownmessage)
- [net.out.SendGameChatMessage](#netoutsendgamechatmessage)
- [net.out.SendInviteToCustomGameRoomMessage](#netoutsendinvitetocustomgameroommessage)
- [net.out.SendInviteToPartyMessage](#netoutsendinvitetopartymessage)
- [net.out.SendLaneSkinMessage](#netoutsendlaneskinmessage)
- [net.out.SendMapPingMessage](#netoutsendmappingmessage)
- [net.out.SendModeVotingVoteMessage](#netoutsendmodevotingvotemessage)
- [net.out.SendRefreshLoadingProgressMessage](#netoutsendrefreshloadingprogressmessage)
- [net.out.SetAfkStatusMessage](#netoutsetafkstatusmessage)
- [net.out.SetCustomGamePlayerSettingMessage](#netoutsetcustomgameplayersettingmessage)
- [net.out.SetCustomGameSettingMessage](#netoutsetcustomgamesettingmessage)
- [net.out.SetCustomGameSharedSettingMessage](#netoutsetcustomgamesharedsettingmessage)
- [net.out.SkipTutorialMessage](#netoutskiptutorialmessage)
- [net.out.StartCustomClassicGameMessage](#netoutstartcustomclassicgamemessage)
- [net.out.StayAsTeamMessage](#netoutstayasteammessage)
- [net.out.SubmitSpecialCouponMessage](#netoutsubmitspecialcouponmessage)
- [net.out.TellPartyMyCampaignDlcOwnershipMessage](#netouttellpartymycampaigndlcownershipmessage)
- [net.out.TrainMessage](#netouttrainmessage)
- [net.out.TryCancelAutopauseMessage](#netouttrycancelautopausemessage)
- [net.out.TryCloseSlotMessage](#netouttrycloseslotmessage)
- [net.out.TryJoinChatRoomMessage](#netouttryjoinchatroommessage)
- [net.out.TryJoinCustomGameRoomMessage](#netouttryjoincustomgameroommessage)
- [net.out.TryLeaveCustomGameRoomMessage](#netouttryleavecustomgameroommessage)
- [net.out.TryMoveSlotMessage](#netouttrymoveslotmessage)
- [net.out.TryOpenSlotMessage](#netouttryopenslotmessage)
- [net.out.TryPauseGameMessage](#netouttrypausegamemessage)
- [net.out.TryQueueUpAsPartyMessage](#netouttryqueueupaspartymessage)
- [net.out.TryRefreshCustomGameRoomsMessage](#netouttryrefreshcustomgameroomsmessage)
- [net.out.TryRerollCardTraderMessage](#netouttryrerollcardtradermessage)
- [net.out.TrySetBotSlotMessage](#netouttrysetbotslotmessage)
- [net.out.UnequipItemViaPassMessage](#netoutunequipitemviapassmessage)
- [net.out.UpdateLastActivityMessage](#netoutupdatelastactivitymessage)
- [net.out.UpdateLoginQueuePositionMessage](#netoutupdateloginqueuepositionmessage)
- [net.out.UpdateOwnedDLCMessage](#netoutupdateowneddlcmessage)
- [net.out.UpgradeBatchMessage](#netoutupgradebatchmessage)
- [net.out.ViewCameraBookmarkMessage](#netoutviewcamerabookmarkmessage)
- [net.out.VoluntarilyQuitMessage](#netoutvoluntarilyquitmessage)
- [net.out.WantsToDualBuildMessage](#netoutwantstodualbuildmessage)

</details>

## net.out.AbilityCommandMessage

Client message AbilityCommandMessage (subject 1), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `tick` | integer | yes | Int64 field of AbilityCommandMessage. |
| `orderString` | enum | yes | OrderStrings field of AbilityCommandMessage. One of: None, Attack, Move, AttackMove, AttackMoveApproachTarget, TowerAutoAttack, HoldPosition, Build, Sell, Cancel, CancelUpgrade, Harvest, Deliver, AcceptMythium, AcceptGold, SimpleAura, Bash, BounceAttack, EmpoweredAttack, SplashAttack, VioletWind, NaturesTouch, SummonChaosHound, ConjureDragon, RaiseImp, SkullStew, BloodRush, ManaShield, Overheat, Fatality, Necromancy, MagneticAccelerator, Anaphylaxis, Frenzy, CrushingBlow, StoneForm, Mindwarp, Shrapnel, Hotblood, RangedDamageReduction, SpellDamageReduction, AutoAttackDamageReduction, KillingSpree, Wither, GiantSlayer, Thorns, RampingDamage, Sacrifice, Hero, Ambush, Oracle, JuiceUp, Generator, IonicForce, CellRegrowth, Icewind, SearingArrows, GiantSlayerCurrentHealth, Delicacy, ExplodeOnAttackTargetDeath, Adapt, FishermanTraining, ManaTransferOnUpgrade, EliteFisherman, BigGameHunter, Intellect, Incubation, SplitOnDeath, BurstAttack, SearchForTreasure, SearchForTreasureEffect, LevelUp, Acrobatics, SearchForTreasureUndo, Dominion, ChainHeal, GaiaShield, Immolation, Stampede, LightningHammer, ExplodeOnDeath, AncientPower, SilentScream, Bipolar, SpiritOffering, ArmWithShuriken, ManaTransferOnBecomesFighter, ResetManaOnBecomesTower, ThrowShuriken, Evasion, BloodPrice, DimensionalRift, ActivateRageMode, ManaBlessing, Plunder, ManaBurn, DisableManaRegen, Aegis, FullThrottle, SplashAttackAroundMe, MetalForm, EarlyHarvest, Superbloom, SimpleBuff, MythiumOnAttack, Shadowbreeder, Tenacity, Exuberance, Devotion, ForbiddenFruit, EMP, CompoundInterest, ShortSelling, PotOHoney, SecretStash, Champion, UndoSpiritOffering, ExecutionerExecute, DivineBlessing, Executioner, GlacialTouch, Magician, Protector, Pulverizer, Sorcerer, Titan, Vampire, Villain, Wolverine, Artillery, AtomicAcceleration, RadiantShielding, TriumOfPower, Rage, Reposition, Evolve, UndoSpell, RotatingPotions, RotatingPotionHeal, RotatingPotionMana, RotatingPotionAtkSpd, Sniper, PortalOfTrash, Buzzinator. |
| `units` | list | no | Int16[] field of AbilityCommandMessage. |
| `target` | integer | yes | Int16 field of AbilityCommandMessage. |
| `point` | object | no | Point field of AbilityCommandMessage. |
| `abilityType` | string | yes | String field of AbilityCommandMessage. |

## net.out.AcceptInviteToGuildMessage

Client message AcceptInviteToGuildMessage (subject 78), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `guildId` | string | yes | String field of AcceptInviteToGuildMessage. |
| `inboxMessageId` | string | yes | String field of AcceptInviteToGuildMessage. |
| `senderDisplayName` | string | yes | String field of AcceptInviteToGuildMessage. |

## net.out.AcceptPartyInviteMessage

Client message AcceptPartyInviteMessage (subject 39), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `inviterPlayFabId` | string | yes | String field of AcceptPartyInviteMessage. |

## net.out.AckServerTimeMessage

Client message AckServerTimeMessage (subject 15), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `tick` | integer | yes | Int64 field of AckServerTimeMessage. |

## net.out.AuthenticateAsGameServerMessage

Client message AuthenticateAsGameServerMessage (subject 4), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `secretKey` | string | yes | String field of AuthenticateAsGameServerMessage. |
| `gameId` | string | yes | String field of AuthenticateAsGameServerMessage. |

## net.out.AuthenticateSessionTicketMessage

Client message AuthenticateSessionTicketMessage (subject 3), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `playFabId` | string | yes | String field of AuthenticateSessionTicketMessage. |
| `sessionTicket` | string | yes | String field of AuthenticateSessionTicketMessage. |
| `partyMembers` | list | no | String[] field of AuthenticateSessionTicketMessage. |
| `partyJoinTime` | integer | yes | Int64 field of AuthenticateSessionTicketMessage. |
| `savedChatRoomType` | enum | yes | ChatRoomType field of AuthenticateSessionTicketMessage. One of: Standard, Guild, PostGame, CustomGameRoom, InGame, Party. |
| `savedChatRoomName` | string | yes | String field of AuthenticateSessionTicketMessage. |
| `previousGameId` | string | yes | String field of AuthenticateSessionTicketMessage. |
| `previousGameIdHash` | string | yes | String field of AuthenticateSessionTicketMessage. |
| `isSpectate` | bool | yes | Boolean field of AuthenticateSessionTicketMessage. |

## net.out.AvailableForQuickMatchMessage

Client message AvailableForQuickMatchMessage (subject 68), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `timeInQueue` | float | yes | Single field of AvailableForQuickMatchMessage. |

## net.out.BrowseGuildsSearchByAbbreviationMessage

Client message BrowseGuildsSearchByAbbreviationMessage (subject 79), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `guildAbbreviation` | string | yes | String field of BrowseGuildsSearchByAbbreviationMessage. |

## net.out.BuildMessage

Client message BuildMessage (subject 0), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `tick` | integer | yes | Int64 field of BuildMessage. |
| `builder` | integer | yes | Int16 field of BuildMessage. |
| `unitType` | string | yes | String field of BuildMessage. |
| `point` | object | no | Point field of BuildMessage. |
| `facing` | object | no | AngleValue field of BuildMessage. |

## net.out.CancelMatchmakingRequestMessage

Client message CancelMatchmakingRequestMessage (subject 25), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `queueType` | enum | yes | QueueType field of CancelMatchmakingRequestMessage. One of: Normal, Casual, Practice, Custom, Sandbox, CasualNoob, Classic, ClassicNoob, ClassicSortaNoob, Arcade, BeginnerBots, VeryEasyBots, EasyBots, MediumBots, HardBots, InsaneBots, ExpertBots, MasterBots, SeniorMasterBots, GrandmasterBots, QuickMatch, Challenge, None, Pve. |
| `cancellationReason` | enum | yes | MatchmakingCancellationReason field of CancelMatchmakingRequestMessage. One of: Voluntary, LeaveForQuickMatch, MatchmakingError, QuitApplication, FailedValidationOnLobby, FailedValidationOnClient, ClientInternalOrTimeoutError, ClientUnknownApiError, PartyMemberLeftOrDisconnected, PartyMemberJoined. |
| `debugReason` | string | yes | String field of CancelMatchmakingRequestMessage. |

## net.out.CancelTrainMessage

Client message CancelTrainMessage (subject 4), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `tick` | integer | yes | Int64 field of CancelTrainMessage. |
| `unit` | integer | yes | Int16 field of CancelTrainMessage. |

## net.out.CastInboxVoteMessage

Client message CastInboxVoteMessage (subject 102), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `id` | string | yes | String field of CastInboxVoteMessage. |
| `question` | string | yes | String field of CastInboxVoteMessage. |
| `selectedOptionId` | integer | yes | Int32 field of CastInboxVoteMessage. |
| `selectedOptionLabel` | string | yes | String field of CastInboxVoteMessage. |
| `senderDisplayName` | string | yes | String field of CastInboxVoteMessage. |
| `senderPlayFabId` | string | yes | String field of CastInboxVoteMessage. |
| `senderCountryCode` | string | yes | String field of CastInboxVoteMessage. |
| `senderLevel` | integer | yes | Int32 field of CastInboxVoteMessage. |
| `senderRankedElo` | integer | yes | Int32 field of CastInboxVoteMessage. |
| `senderRankedGames` | integer | yes | Int32 field of CastInboxVoteMessage. |
| `senderClassicElo` | integer | yes | Int32 field of CastInboxVoteMessage. |
| `senderClassicGames` | integer | yes | Int32 field of CastInboxVoteMessage. |
| `senderTotalValueUsd` | float | yes | Single field of CastInboxVoteMessage. |
| `senderBehaviorScorePercentage` | float | yes | Single field of CastInboxVoteMessage. |

## net.out.ChatRoomCommandMessage

Client message ChatRoomCommandMessage (subject 36), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `command` | string | yes | String field of ChatRoomCommandMessage. |
| `argument` | string | yes | String field of ChatRoomCommandMessage. |

## net.out.ChooseExtraGoldVariantMessage

Client message ChooseExtraGoldVariantMessage (subject 89), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `variantNumber` | integer | yes | Int32 field of ChooseExtraGoldVariantMessage. |

## net.out.ChooseInitialExperienceLevelMessage

Client message ChooseInitialExperienceLevelMessage (subject 81), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `initialExperienceLevel` | string | yes | String field of ChooseInitialExperienceLevelMessage. |

## net.out.ChooseMastermindVariantMessage

Client message ChooseMastermindVariantMessage (subject 74), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `variant` | enum | yes | MastermindVariant field of ChooseMastermindVariantMessage. One of: None, LockIn, Greed, Redraw, Yolo, Chaos, Hybrid, Fiesta, CashOut, Castle, Cartel, Champion, Kingsguard, Scrapper, Megamind, Saboteur, Stash, Miner, Aristocrat, Moneylender, Shepherd, Evolution, Swarm, Ace. |
| `unitTypes` | list | no | String[] field of ChooseMastermindVariantMessage. |

## net.out.ChooseMissionMessage

Client message ChooseMissionMessage (subject 53), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `missionId` | string | yes | String field of ChooseMissionMessage. |
| `hardMode` | bool | yes | Boolean field of ChooseMissionMessage. |
| `starNumber` | integer | yes | Int32 field of ChooseMissionMessage. |

## net.out.ChoosePowerupMessage

Client message ChoosePowerupMessage (subject 9), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `powerupType` | string | yes | String field of ChoosePowerupMessage. |
| `isSubpowerup` | bool | yes | Boolean field of ChoosePowerupMessage. |

## net.out.ClaimQuestMessage

Client message ClaimQuestMessage (subject 109), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `claimQuestIndex` | integer | yes | Int32 field of ClaimQuestMessage. |

## net.out.ClientConnectedToLoginMessage

Client message ClientConnectedToLoginMessage (subject 8), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `connectionId` | integer | yes | UInt16 field of ClientConnectedToLoginMessage. |

## net.out.ClientLoginHandshakeMessage

Client message ClientLoginHandshakeMessage (subject 9), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `playFabId` | string | yes | String field of ClientLoginHandshakeMessage. |

## net.out.ClientTimeSyncedGameLoadMessage

Client message ClientTimeSyncedGameLoadMessage (subject 114), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `currentTime` | integer | yes | Int64 field of ClientTimeSyncedGameLoadMessage. |

## net.out.ClientToServerKeepAliveMessage

Client message ClientToServerKeepAliveMessage (subject 95), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `tick` | integer | yes | Int64 field of ClientToServerKeepAliveMessage. |

## net.out.CollectMasteryRewardMessage

Client message CollectMasteryRewardMessage (subject 100), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `unitType` | string | yes | String field of CollectMasteryRewardMessage. |

## net.out.CollectPiggybankMessage

Client message CollectPiggybankMessage (subject 120), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `expectedGold` | integer | yes | Int32 field of CollectPiggybankMessage. |

## net.out.ConsumeItemMessage

Client message ConsumeItemMessage (subject 52), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `itemInstanceId` | string | yes | String field of ConsumeItemMessage. |

## net.out.ConvertItemToEssenceMessage

Client message ConvertItemToEssenceMessage (subject 75), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `itemType` | string | yes | String field of ConvertItemToEssenceMessage. |

## net.out.DoneLoadingGameMessage

Client message DoneLoadingGameMessage (subject 14), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `playerName` | string | yes | String field of DoneLoadingGameMessage. |

## net.out.EquipItemViaPassMessage

Client message EquipItemViaPassMessage (subject 122), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`; cosmetic (local servers only).

| Field | Type | Editable | Notes |
|---|---|---|---|
| `itemId` | string | yes | String field of EquipItemViaPassMessage. |
| `itemClass` | string | yes | String field of EquipItemViaPassMessage. |
| `currentSkin` | string | yes | String field of EquipItemViaPassMessage. |

## net.out.FinishedLoadingScreenMessage

Client message FinishedLoadingScreenMessage (subject 13), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `hash64` | string | yes | String field of FinishedLoadingScreenMessage. |

## net.out.ForceRefreshAnotherPlayerInbox

Client message ForceRefreshAnotherPlayerInbox (subject 117), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `targetPlayFabId` | string | yes | String field of ForceRefreshAnotherPlayerInbox. |

## net.out.ForwardedCreatePartyMessage

Client message ForwardedCreatePartyMessage (subject 62), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `leaderPlayFabId` | string | yes | String field of ForwardedCreatePartyMessage. |
| `partyPlayFabIds` | list | no | List of String field of ForwardedCreatePartyMessage. |

## net.out.ForwardedEnteredOrLeftMatchmakingV2Message

Client message ForwardedEnteredOrLeftMatchmakingV2Message (subject 67), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `playFabId` | string | yes | String field of ForwardedEnteredOrLeftMatchmakingV2Message. |
| `entering` | bool | yes | Boolean field of ForwardedEnteredOrLeftMatchmakingV2Message. |

## net.out.ForwardedJoinPartyMessage

Client message ForwardedJoinPartyMessage (subject 60), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `inviteePlayFabId` | string | yes | String field of ForwardedJoinPartyMessage. |
| `autoJoin` | bool | yes | Boolean field of ForwardedJoinPartyMessage. |

## net.out.ForwardedLeavePartyMessage

Client message ForwardedLeavePartyMessage (subject 61), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `leaverPlayFabId` | string | yes | String field of ForwardedLeavePartyMessage. |
| `partyMembers` | list | no | List of String field of ForwardedLeavePartyMessage. |
| `flags` | enum | yes | PartyUpdateOptions field of ForwardedLeavePartyMessage. One of: None, DontSync, DontFormRemainderParty, DontFormSoloParty, VoluntaryLeave, AutoJoin. |

## net.out.GameServerWelcomeMessage

Client message GameServerWelcomeMessage (subject 1), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `connectionId` | integer | yes | UInt16 field of GameServerWelcomeMessage. |
| `matchInfo` | object | no | Match field of GameServerWelcomeMessage. |
| `LeftTeamEffectiveRating` | float | yes | Single field of GameServerWelcomeMessage. |
| `RightTeamEffectiveRating` | float | yes | Single field of GameServerWelcomeMessage. |
| `LeftTeamWinDelta` | float | yes | Single field of GameServerWelcomeMessage. |
| `RightTeamWinDelta` | float | yes | Single field of GameServerWelcomeMessage. |
| `GameStartTime` | integer | yes | Int64 field of GameServerWelcomeMessage. |
| `GameVersionString` | string | yes | String field of GameServerWelcomeMessage. |
| `hostname` | string | yes | String field of GameServerWelcomeMessage. |
| `tcpPort` | integer | yes | UInt32 field of GameServerWelcomeMessage. |
| `udpPort` | integer | yes | UInt32 field of GameServerWelcomeMessage. |
| `slotIds` | list | no | String[] field of GameServerWelcomeMessage. |
| `displayNames` | list | no | String[] field of GameServerWelcomeMessage. |
| `totalXps` | list | no | Int32[] field of GameServerWelcomeMessage. |
| `ratings` | list | no | Single[] field of GameServerWelcomeMessage. |
| `avatars` | list | no | String[] field of GameServerWelcomeMessage. Cosmetic. |
| `profileModifiers` | list | no | LoadingScreenProfileModifier[] field of GameServerWelcomeMessage. Cosmetic. |
| `isReconnect` | bool | yes | Boolean field of GameServerWelcomeMessage. |
| `isSpectate` | bool | yes | Boolean field of GameServerWelcomeMessage. |
| `hexGameId` | string | yes | String field of GameServerWelcomeMessage. |
| `debugInfo` | string | yes | String field of GameServerWelcomeMessage. |
| `buildId` | string | yes | String field of GameServerWelcomeMessage. |
| `serverId` | string | yes | String field of GameServerWelcomeMessage. |
| `startedTicks` | integer | yes | Int64 field of GameServerWelcomeMessage. |
| `missionId` | string | yes | String field of GameServerWelcomeMessage. |
| `missionHardMode` | bool | yes | Boolean field of GameServerWelcomeMessage. |
| `missionStarNumber` | integer | yes | Int32 field of GameServerWelcomeMessage. |
| `incomeBonuses` | list | no | Int32[] field of GameServerWelcomeMessage. |
| `earthKingUnitTypeOverride` | string | yes | String field of GameServerWelcomeMessage. |
| `skyKingUnitTypeOverride` | string | yes | String field of GameServerWelcomeMessage. |

## net.out.GiftAFriendMessage

Client message GiftAFriendMessage (subject 91), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `friendPlayFabId` | string | yes | String field of GiftAFriendMessage. |
| `friendDisplayName` | string | yes | String field of GiftAFriendMessage. |

## net.out.GiftPEMessage

Client message GiftPEMessage (subject 107), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `gifteePlayFabId` | string | yes | String field of GiftPEMessage. |
| `gifteeMessage` | string | yes | String field of GiftPEMessage. |
| `itemInstanceId` | string | yes | String field of GiftPEMessage. |

## net.out.GuildClientActionMessage

Client message GuildClientActionMessage (subject 80), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `guildClientAction` | enum | yes | GuildClientActionType field of GuildClientActionMessage. One of: CreateGuild. |

## net.out.HireMessage

Client message HireMessage (subject 2), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `tick` | integer | yes | Int64 field of HireMessage. |
| `builder` | integer | yes | Int16 field of HireMessage. |
| `unitType` | string | yes | String field of HireMessage. |
| `sentFromQueue` | bool | yes | Boolean field of HireMessage. |

## net.out.InQueueRequestMessage

Client message InQueueRequestMessage (subject 116), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `requestedQueueType` | enum | yes | QueueType field of InQueueRequestMessage. One of: Normal, Casual, Practice, Custom, Sandbox, CasualNoob, Classic, ClassicNoob, ClassicSortaNoob, Arcade, BeginnerBots, VeryEasyBots, EasyBots, MediumBots, HardBots, InsaneBots, ExpertBots, MasterBots, SeniorMasterBots, GrandmasterBots, QuickMatch, Challenge, None, Pve. |
| `partyMembers` | list | no | List of String field of InQueueRequestMessage. |
| `autoQueueIfClear` | bool | yes | Boolean field of InQueueRequestMessage. |

## net.out.InitMessage

Client message InitMessage (subject 0), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `gameId` | string | yes | String field of InitMessage. |
| `connectionId` | integer | yes | UInt16 field of InitMessage. |
| `titleId` | string | yes | String field of InitMessage. |

## net.out.KickFromPartyMessage

Client message KickFromPartyMessage (subject 42), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `targetPlayFabId` | string | yes | String field of KickFromPartyMessage. |

## net.out.LeavePartyMessage

Client message LeavePartyMessage (subject 41), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `tick` | integer | yes | Int64 field of LeavePartyMessage. |

## net.out.LendMoneyMessage

Client message LendMoneyMessage (subject 126), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `expectedGold` | integer | yes | Int32 field of LendMoneyMessage. |

## net.out.LoadSavedTowerBuildMessage

Client message LoadSavedTowerBuildMessage (subject 64), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `serializedBuild` | string | yes | String field of LoadSavedTowerBuildMessage. |

## net.out.LobbyReadyMessage

Client message LobbyReadyMessage (subject 5), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `connectionId` | integer | yes | UInt16 field of LobbyReadyMessage. |
| `ip` | string | yes | String field of LobbyReadyMessage. |
| `tcpPort` | integer | yes | Int32 field of LobbyReadyMessage. |
| `udpPort` | integer | yes | Int32 field of LobbyReadyMessage. |
| `serverId` | string | yes | String field of LobbyReadyMessage. |

## net.out.LogToServerMessage

Client message LogToServerMessage (subject 93), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `message` | string | yes | String field of LogToServerMessage. |
| `customTag` | string | yes | String field of LogToServerMessage. |

## net.out.MatchFoundActionPropagationMessage

Client message MatchFoundActionPropagationMessage (subject 113), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `action` | enum | yes | MatchFoundAction field of MatchFoundActionPropagationMessage. One of: None, Accepted, Declined. |

## net.out.OkLetsDualBuildMessage

Client message OkLetsDualBuildMessage (subject 97), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `player` | integer | yes | UInt16 field of OkLetsDualBuildMessage. |
| `crossPartner` | integer | yes | UInt16 field of OkLetsDualBuildMessage. |

## net.out.PartyMemberMatchFoundMessage

Client message PartyMemberMatchFoundMessage (subject 71), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `playFabId` | string | yes | String field of PartyMemberMatchFoundMessage. |
| `matchId` | string | yes | String field of PartyMemberMatchFoundMessage. |
| `queueName` | string | yes | String field of PartyMemberMatchFoundMessage. |

## net.out.PowerSendMessage

Client message PowerSendMessage (subject 115), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `tick` | integer | yes | Int64 field of PowerSendMessage. |

## net.out.QueueActionMessage

Client message QueueActionMessage (subject 99), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `sourceUnit` | integer | yes | Int16 field of QueueActionMessage. |
| `queueActionType` | enum | yes | QueueActionType field of QueueActionMessage. One of: QueueMercenary, QueueWorker, QueueKingUpgrade. |
| `id` | string | yes | String field of QueueActionMessage. |
| `isCancel` | bool | yes | Boolean field of QueueActionMessage. |
| `forceSendMercenariesImmediately` | bool | yes | Boolean field of QueueActionMessage. |

## net.out.ReadyForQuickMatchMessage

Client message ReadyForQuickMatchMessage (subject 69), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `playFabId` | string | yes | String field of ReadyForQuickMatchMessage. |
| `partyOwnerPlayFabId` | string | yes | String field of ReadyForQuickMatchMessage. |
| `difficulty` | enum | yes | BotDifficulty field of ReadyForQuickMatchMessage. One of: SuperEasy, Easy, Medium, Hard. |

## net.out.RefreshAreaOfInterestMessage

Client message RefreshAreaOfInterestMessage (subject 7), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `area` | object | no | Rectangle field of RefreshAreaOfInterestMessage. |
| `cameraHeight` | float | yes | Single field of RefreshAreaOfInterestMessage. |

## net.out.RefreshAutosendEnabledMessage

Client message RefreshAutosendEnabledMessage (subject 86), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `enabled` | bool | yes | Boolean field of RefreshAutosendEnabledMessage. |
| `decision` | enum | yes | SendDecision field of RefreshAutosendEnabledMessage. One of: None, Save, Income, Power. |

## net.out.RefreshBuildCursorMessage

Client message RefreshBuildCursorMessage (subject 101), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `shortUnitType` | integer | yes | UInt16 field of RefreshBuildCursorMessage. |
| `point` | object | no | Point field of RefreshBuildCursorMessage. |
| `tick` | integer | yes | Int32 field of RefreshBuildCursorMessage. |
| `messageNumber` | integer | yes | Int32 field of RefreshBuildCursorMessage. |

## net.out.RejectInviteToPartyMessage

Client message RejectInviteToPartyMessage (subject 40), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `displayName` | string | yes | String field of RejectInviteToPartyMessage. |

## net.out.RequestAcceptPartyInviteMessage

Client message RequestAcceptPartyInviteMessage (subject 70), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `targetPlayFabId` | string | yes | String field of RequestAcceptPartyInviteMessage. |

## net.out.RequestAutomaticItemUnlockMessage

Client message RequestAutomaticItemUnlockMessage (subject 94), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `sourceItemType` | string | yes | String field of RequestAutomaticItemUnlockMessage. |

## net.out.RequestAvatarMessage

Client message RequestAvatarMessage (subject 46), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`; cosmetic (local servers only).

| Field | Type | Editable | Notes |
|---|---|---|---|
| `avatarImage` | string | yes | String field of RequestAvatarMessage. |
| `friendsToUpdate` | list | no | List of String field of RequestAvatarMessage. |

## net.out.RequestBackendDataMessage

Client message RequestBackendDataMessage (subject 57), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `callbackNumber` | integer | yes | Int32 field of RequestBackendDataMessage. |
| `keys` | list | no | List of String field of RequestBackendDataMessage. |
| `requestType` | enum | yes | BackendRequestType field of RequestBackendDataMessage. One of: FullPlayerProfile, MiniPlayerProfile. |

## net.out.RequestChatRoomSubscribersMessage

Client message RequestChatRoomSubscribersMessage (subject 59), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `channelName` | string | yes | String field of RequestChatRoomSubscribersMessage. |
| `playFabIds` | list | no | List of String field of RequestChatRoomSubscribersMessage. |
| `includeGrayNames` | bool | yes | Boolean field of RequestChatRoomSubscribersMessage. |

## net.out.RequestClassicInHouseGameServerMessage

Client message RequestClassicInHouseGameServerMessage (subject 84), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `partyMemberPlayFabIds` | list | no | List of String field of RequestClassicInHouseGameServerMessage. |
| `queueType` | enum | yes | QueueType field of RequestClassicInHouseGameServerMessage. One of: Normal, Casual, Practice, Custom, Sandbox, CasualNoob, Classic, ClassicNoob, ClassicSortaNoob, Arcade, BeginnerBots, VeryEasyBots, EasyBots, MediumBots, HardBots, InsaneBots, ExpertBots, MasterBots, SeniorMasterBots, GrandmasterBots, QuickMatch, Challenge, None, Pve. |

## net.out.RequestCustomGameRoomMessage

Client message RequestCustomGameRoomMessage (subject 22), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `queueType` | enum | yes | QueueType field of RequestCustomGameRoomMessage. One of: Normal, Casual, Practice, Custom, Sandbox, CasualNoob, Classic, ClassicNoob, ClassicSortaNoob, Arcade, BeginnerBots, VeryEasyBots, EasyBots, MediumBots, HardBots, InsaneBots, ExpertBots, MasterBots, SeniorMasterBots, GrandmasterBots, QuickMatch, Challenge, None, Pve. |

## net.out.RequestCustomGameServerMessage

Client message RequestCustomGameServerMessage (subject 23), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `tick` | integer | yes | Int64 field of RequestCustomGameServerMessage. |

## net.out.RequestDiscordChatHistory

Client message RequestDiscordChatHistory (subject 73), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `tick` | integer | yes | Int64 field of RequestDiscordChatHistory. |

## net.out.RequestDisplayNameMessage

Client message RequestDisplayNameMessage (subject 21), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `displayName` | string | yes | String field of RequestDisplayNameMessage. |
| `isConfirmed` | bool | yes | Boolean field of RequestDisplayNameMessage. |

## net.out.RequestGameServerWelcomeMessage

Client message RequestGameServerWelcomeMessage (subject 7), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `tick` | integer | yes | Int64 field of RequestGameServerWelcomeMessage. |

## net.out.RequestGuildUpdateMessage

Client message RequestGuildUpdateMessage (subject 77), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `updateType` | enum | yes | GuildUpdateType field of RequestGuildUpdateMessage. One of: SetAbbreviation, SetName, SetTagline, SetNotice, LeaveGuild, DisbandGuild, KickMember, InviteMember, RevokeInvitation, RejectInvitation, AcceptApplication, RejectApplication, SubmitApplication, ChangeRole, SetTitle, DonateCard, SetAvatar, SetEmblem, SetDiscord. |
| `value` | string | yes | String field of RequestGuildUpdateMessage. |
| `arg1` | string | yes | String field of RequestGuildUpdateMessage. |
| `senderDisplayName` | string | yes | String field of RequestGuildUpdateMessage. |
| `targetDisplayName` | string | yes | String field of RequestGuildUpdateMessage. |
| `debugSenderPlayFabId` | string | yes | String field of RequestGuildUpdateMessage. |
| `silent` | bool | yes | Boolean field of RequestGuildUpdateMessage. |
| `cards` | list | no | List of String field of RequestGuildUpdateMessage. |

## net.out.RequestLinkedAccountsMessage

Client message RequestLinkedAccountsMessage (subject 108), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `playFabId` | string | yes | String field of RequestLinkedAccountsMessage. |
| `addAsFriend` | bool | yes | Boolean field of RequestLinkedAccountsMessage. |
| `sendInboxMessage` | bool | yes | Boolean field of RequestLinkedAccountsMessage. |

## net.out.RequestLiveGamesMessage

Client message RequestLiveGamesMessage (subject 127), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`.

## net.out.RequestLoadingProgressesMessage

Client message RequestLoadingProgressesMessage (subject 55), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `tick` | integer | yes | Int64 field of RequestLoadingProgressesMessage. |

## net.out.RequestLobbyCallbackMessage

Client message RequestLobbyCallbackMessage (subject 44), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `callbackId` | string | yes | String field of RequestLobbyCallbackMessage. |
| `functionType` | enum | yes | LobbyFunctionTypes field of RequestLobbyCallbackMessage. One of: RequestPlayerProfile. |
| `dataJSON` | string | yes | String field of RequestLobbyCallbackMessage. |

## net.out.RequestMapFileMessage

Client message RequestMapFileMessage (subject 12), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `mapName` | string | yes | String field of RequestMapFileMessage. |

## net.out.RequestMatchmadeGameServerMessage

Client message RequestMatchmadeGameServerMessage (subject 24), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `queueType` | enum | yes | QueueType field of RequestMatchmadeGameServerMessage. One of: Normal, Casual, Practice, Custom, Sandbox, CasualNoob, Classic, ClassicNoob, ClassicSortaNoob, Arcade, BeginnerBots, VeryEasyBots, EasyBots, MediumBots, HardBots, InsaneBots, ExpertBots, MasterBots, SeniorMasterBots, GrandmasterBots, QuickMatch, Challenge, None, Pve. |

## net.out.RequestMatchmakingRadarUpdateMessage

Client message RequestMatchmakingRadarUpdateMessage (subject 119), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `radar` | object | no | MatchmakingRadarProperties field of RequestMatchmakingRadarUpdateMessage. |

## net.out.RequestMatchmakingTweakMessage

Client message RequestMatchmakingTweakMessage (subject 26), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `hurryUp` | bool | yes | Boolean field of RequestMatchmakingTweakMessage. |

## net.out.RequestMatchmakingV2Message

Client message RequestMatchmakingV2Message (subject 66), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `queueType` | enum | yes | QueueType field of RequestMatchmakingV2Message. One of: Normal, Casual, Practice, Custom, Sandbox, CasualNoob, Classic, ClassicNoob, ClassicSortaNoob, Arcade, BeginnerBots, VeryEasyBots, EasyBots, MediumBots, HardBots, InsaneBots, ExpertBots, MasterBots, SeniorMasterBots, GrandmasterBots, QuickMatch, Challenge, None, Pve. |
| `partyMembers` | list | no | List of String field of RequestMatchmakingV2Message. |

## net.out.RequestOpeningsLeaderboardMessage

Client message RequestOpeningsLeaderboardMessage (subject 87), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `tick` | integer | yes | Int64 field of RequestOpeningsLeaderboardMessage. |

## net.out.RequestOpeningsMatchHistoryMessage

Client message RequestOpeningsMatchHistoryMessage (subject 88), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `unitType` | string | yes | String field of RequestOpeningsMatchHistoryMessage. |

## net.out.RequestPlayVsAIGameServerMessage

Client message RequestPlayVsAIGameServerMessage (subject 65), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `partyMemberPlayFabIds` | list | no | List of String field of RequestPlayVsAIGameServerMessage. |
| `queueType` | enum | yes | QueueType field of RequestPlayVsAIGameServerMessage. One of: Normal, Casual, Practice, Custom, Sandbox, CasualNoob, Classic, ClassicNoob, ClassicSortaNoob, Arcade, BeginnerBots, VeryEasyBots, EasyBots, MediumBots, HardBots, InsaneBots, ExpertBots, MasterBots, SeniorMasterBots, GrandmasterBots, QuickMatch, Challenge, None, Pve. |

## net.out.RequestRefreshGameCoachTipMessage

Client message RequestRefreshGameCoachTipMessage (subject 83), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `tick` | integer | yes | Int64 field of RequestRefreshGameCoachTipMessage. |

## net.out.RequestReportPlayerMessage

Client message RequestReportPlayerMessage (subject 49), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `targetPlayFabId` | string | yes | String field of RequestReportPlayerMessage. |
| `comment` | string | yes | String field of RequestReportPlayerMessage. |
| `category` | enum | yes | ReportPlayerCategory field of RequestReportPlayerMessage. One of: Griefing, VerbalAbuse, OffensiveName, Leaving, Other. |
| `toxicityInfo` | object | no | FairPlayToxicityInfo field of RequestReportPlayerMessage. |

## net.out.RequestSteamIdMessage

Client message RequestSteamIdMessage (subject 50), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `playFabId` | string | yes | String field of RequestSteamIdMessage. |
| `displayName` | string | yes | String field of RequestSteamIdMessage. |
| `pchDialog` | string | yes | String field of RequestSteamIdMessage. |

## net.out.RequestSyncUnitMessage

Client message RequestSyncUnitMessage (subject 10), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `unit` | integer | yes | Int16 field of RequestSyncUnitMessage. |

## net.out.RequestTaglineMessage

Client message RequestTaglineMessage (subject 45), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `tagline` | string | yes | String field of RequestTaglineMessage. |
| `friendsToUpdate` | list | no | List of String field of RequestTaglineMessage. |

## net.out.RequestTwitchMessage

Client message RequestTwitchMessage (subject 47), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `tick` | integer | yes | Int64 field of RequestTwitchMessage. |

## net.out.RerollQuestMessage

Client message RerollQuestMessage (subject 110), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`.

## net.out.ResearchMessage

Client message ResearchMessage (subject 6), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `tick` | integer | yes | Int64 field of ResearchMessage. |
| `researchType` | string | yes | String field of ResearchMessage. |
| `level` | integer | yes | Int32 field of ResearchMessage. |

## net.out.SelectMessage

Client message SelectMessage (subject 5), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `unit` | integer | yes | Int16 field of SelectMessage. |
| `tick` | integer | yes | Int64 field of SelectMessage. |

## net.out.SelfMatchFoundActionMessage

Client message SelfMatchFoundActionMessage (subject 112), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `action` | enum | yes | MatchFoundAction field of SelfMatchFoundActionMessage. One of: None, Accepted, Declined. |

## net.out.SendBotCommandMessage

Client message SendBotCommandMessage (subject 54), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `commandType` | enum | yes | BotCommandType field of SendBotCommandMessage. One of: HireMercenary, TrainWorker, DeployFighter. |
| `args` | list | no | String[] field of SendBotCommandMessage. |

## net.out.SendChatRoomChatMessage

Client message SendChatRoomChatMessage (subject 20), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `message` | string | yes | String field of SendChatRoomChatMessage. |

## net.out.SendDiscordChatMessage

Client message SendDiscordChatMessage (subject 104), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `message` | string | yes | String field of SendDiscordChatMessage. |
| `senderName` | string | yes | String field of SendDiscordChatMessage. |
| `avatar` | string | yes | String field of SendDiscordChatMessage. Cosmetic. |
| `discordMessageType` | enum | yes | DiscordMessageType field of SendDiscordChatMessage. One of: Rooms, LobbyRestarts, ServerBugs, Tournament, LiskDebug, GuildMonitoring, ShopMonitoring, VipRoom, TheLounge, ClientBugs, GlobalChatTest, MatchmakingDebug, GeneralChat, PressMonitoring, FraudMonitoring, BotCommands, Engineering, NameReports. |

## net.out.SendEmoteMessage

Client message SendEmoteMessage (subject 106), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `emoteIndex` | integer | yes | Int32 field of SendEmoteMessage. Cosmetic. |
| `animationType` | string | yes | String field of SendEmoteMessage. Cosmetic. |
| `point` | object | no | Point field of SendEmoteMessage. |

## net.out.SendEnableDoubleDownMessage

Client message SendEnableDoubleDownMessage (subject 124), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `enableDoubleDown` | bool | yes | Boolean field of SendEnableDoubleDownMessage. |

## net.out.SendGameChatMessage

Client message SendGameChatMessage (subject 11), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `allChat` | bool | yes | Boolean field of SendGameChatMessage. |
| `messageType` | enum | yes | ChatMessageType field of SendGameChatMessage. One of: Standard, Affirmative, Unsure, Alert, StandardLong, Party, Whisper, System, Discord, Guild, GuildNotice, ExpectingSend, ThinkingAboutSending. |
| `message` | string | yes | String field of SendGameChatMessage. |

## net.out.SendInviteToCustomGameRoomMessage

Client message SendInviteToCustomGameRoomMessage (subject 27), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `displayName` | string | yes | String field of SendInviteToCustomGameRoomMessage. |
| `playFabId` | string | yes | String field of SendInviteToCustomGameRoomMessage. |

## net.out.SendInviteToPartyMessage

Client message SendInviteToPartyMessage (subject 38), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `playFabId` | string | yes | String field of SendInviteToPartyMessage. |
| `displayName` | string | yes | String field of SendInviteToPartyMessage. |

## net.out.SendLaneSkinMessage

Client message SendLaneSkinMessage (subject 125), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`; cosmetic (local servers only).

| Field | Type | Editable | Notes |
|---|---|---|---|
| `modId` | string | yes | String field of SendLaneSkinMessage. |

## net.out.SendMapPingMessage

Client message SendMapPingMessage (subject 16), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `pingType` | enum | yes | PingType field of SendMapPingMessage. One of: None, Regular, OnMyWay, Target, Warning, Question, Help, RegularGround, Checkmark, ReachedKing, LeakedThem. |
| `point` | object | no | Point field of SendMapPingMessage. |

## net.out.SendModeVotingVoteMessage

Client message SendModeVotingVoteMessage (subject 103), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `ready` | bool | yes | Boolean field of SendModeVotingVoteMessage. |
| `vote1` | integer | yes | Int32 field of SendModeVotingVoteMessage. |
| `vote2` | integer | yes | Int32 field of SendModeVotingVoteMessage. |

## net.out.SendRefreshLoadingProgressMessage

Client message SendRefreshLoadingProgressMessage (subject 51), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `progress` | float | yes | Single field of SendRefreshLoadingProgressMessage. |

## net.out.SetAfkStatusMessage

Client message SetAfkStatusMessage (subject 18), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `afk` | bool | yes | Boolean field of SetAfkStatusMessage. |
| `longAfk` | bool | yes | Boolean field of SetAfkStatusMessage. |

## net.out.SetCustomGamePlayerSettingMessage

Client message SetCustomGamePlayerSettingMessage (subject 56), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `key` | string | yes | String field of SetCustomGamePlayerSettingMessage. |
| `player` | integer | yes | UInt16 field of SetCustomGamePlayerSettingMessage. |
| `value` | string | yes | String field of SetCustomGamePlayerSettingMessage. |

## net.out.SetCustomGameSettingMessage

Client message SetCustomGameSettingMessage (subject 37), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `key` | string | yes | String field of SetCustomGameSettingMessage. |
| `value` | string | yes | String field of SetCustomGameSettingMessage. |

## net.out.SetCustomGameSharedSettingMessage

Client message SetCustomGameSharedSettingMessage (subject 58), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `key` | string | yes | String field of SetCustomGameSharedSettingMessage. |
| `value` | bool | yes | Boolean field of SetCustomGameSharedSettingMessage. |

## net.out.SkipTutorialMessage

Client message SkipTutorialMessage (subject 85), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `tick` | integer | yes | Int64 field of SkipTutorialMessage. |

## net.out.StartCustomClassicGameMessage

Client message StartCustomClassicGameMessage (subject 90), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `queueType` | enum | yes | QueueType field of StartCustomClassicGameMessage. One of: Normal, Casual, Practice, Custom, Sandbox, CasualNoob, Classic, ClassicNoob, ClassicSortaNoob, Arcade, BeginnerBots, VeryEasyBots, EasyBots, MediumBots, HardBots, InsaneBots, ExpertBots, MasterBots, SeniorMasterBots, GrandmasterBots, QuickMatch, Challenge, None, Pve. |
| `tick` | integer | yes | Int64 field of StartCustomClassicGameMessage. |

## net.out.StayAsTeamMessage

Client message StayAsTeamMessage (subject 43), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `gameId` | string | yes | String field of StayAsTeamMessage. |
| `isWestTeam` | bool | yes | Boolean field of StayAsTeamMessage. |

## net.out.SubmitSpecialCouponMessage

Client message SubmitSpecialCouponMessage (subject 118), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `couponCode` | string | yes | String field of SubmitSpecialCouponMessage. |

## net.out.TellPartyMyCampaignDlcOwnershipMessage

Client message TellPartyMyCampaignDlcOwnershipMessage (subject 98), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `campaignDlcsOwned` | list | no | List of String field of TellPartyMyCampaignDlcOwnershipMessage. |

## net.out.TrainMessage

Client message TrainMessage (subject 3), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `tick` | integer | yes | Int64 field of TrainMessage. |
| `builder` | integer | yes | Int16 field of TrainMessage. |
| `unitType` | string | yes | String field of TrainMessage. |

## net.out.TryCancelAutopauseMessage

Client message TryCancelAutopauseMessage (subject 92), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `tick` | integer | yes | Int64 field of TryCancelAutopauseMessage. |

## net.out.TryCloseSlotMessage

Client message TryCloseSlotMessage (subject 30), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `slot` | integer | yes | UInt16 field of TryCloseSlotMessage. |

## net.out.TryJoinChatRoomMessage

Client message TryJoinChatRoomMessage (subject 35), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `chatRoomType` | enum | yes | ChatRoomType field of TryJoinChatRoomMessage. One of: Standard, Guild, PostGame, CustomGameRoom, InGame, Party. |
| `chatRoomName` | string | yes | String field of TryJoinChatRoomMessage. |

## net.out.TryJoinCustomGameRoomMessage

Client message TryJoinCustomGameRoomMessage (subject 28), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `ownerPlayFabId` | string | yes | String field of TryJoinCustomGameRoomMessage. |

## net.out.TryLeaveCustomGameRoomMessage

Client message TryLeaveCustomGameRoomMessage (subject 33), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `tick` | integer | yes | Int64 field of TryLeaveCustomGameRoomMessage. |

## net.out.TryMoveSlotMessage

Client message TryMoveSlotMessage (subject 32), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `toSlot` | integer | yes | UInt16 field of TryMoveSlotMessage. |

## net.out.TryOpenSlotMessage

Client message TryOpenSlotMessage (subject 29), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `slot` | integer | yes | UInt16 field of TryOpenSlotMessage. |

## net.out.TryPauseGameMessage

Client message TryPauseGameMessage (subject 82), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `attemptNumber` | integer | yes | Int32 field of TryPauseGameMessage. |

## net.out.TryQueueUpAsPartyMessage

Client message TryQueueUpAsPartyMessage (subject 63), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `ticketId` | string | yes | String field of TryQueueUpAsPartyMessage. |
| `party` | object | no | Party field of TryQueueUpAsPartyMessage. |
| `queueType` | enum | yes | QueueType field of TryQueueUpAsPartyMessage. One of: Normal, Casual, Practice, Custom, Sandbox, CasualNoob, Classic, ClassicNoob, ClassicSortaNoob, Arcade, BeginnerBots, VeryEasyBots, EasyBots, MediumBots, HardBots, InsaneBots, ExpertBots, MasterBots, SeniorMasterBots, GrandmasterBots, QuickMatch, Challenge, None, Pve. |

## net.out.TryRefreshCustomGameRoomsMessage

Client message TryRefreshCustomGameRoomsMessage (subject 34), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `tick` | integer | yes | Int64 field of TryRefreshCustomGameRoomsMessage. |

## net.out.TryRerollCardTraderMessage

Client message TryRerollCardTraderMessage (subject 105), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `myRerollsRemaining` | integer | yes | Int32 field of TryRerollCardTraderMessage. |

## net.out.TrySetBotSlotMessage

Client message TrySetBotSlotMessage (subject 31), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `slot` | integer | yes | UInt16 field of TrySetBotSlotMessage. |

## net.out.UnequipItemViaPassMessage

Client message UnequipItemViaPassMessage (subject 123), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`; cosmetic (local servers only).

| Field | Type | Editable | Notes |
|---|---|---|---|
| `itemId` | string | yes | String field of UnequipItemViaPassMessage. |
| `itemClass` | string | yes | String field of UnequipItemViaPassMessage. |

## net.out.UpdateLastActivityMessage

Client message UpdateLastActivityMessage (subject 72), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `reason` | string | yes | String field of UpdateLastActivityMessage. |
| `time` | float | yes | Double field of UpdateLastActivityMessage. |

## net.out.UpdateLoginQueuePositionMessage

Client message UpdateLoginQueuePositionMessage (subject 6), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `position` | integer | yes | Int32 field of UpdateLoginQueuePositionMessage. |

## net.out.UpdateOwnedDLCMessage

Client message UpdateOwnedDLCMessage (subject 48), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `dlcString` | string | yes | String field of UpdateOwnedDLCMessage. |
| `isFreeAccount` | bool | yes | Boolean field of UpdateOwnedDLCMessage. |

## net.out.UpgradeBatchMessage

Client message UpgradeBatchMessage (subject 8), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `tick` | integer | yes | Int64 field of UpgradeBatchMessage. |
| `unitType` | string | yes | String field of UpgradeBatchMessage. |
| `units` | list | no | Int16[] field of UpgradeBatchMessage. |

## net.out.ViewCameraBookmarkMessage

Client message ViewCameraBookmarkMessage (subject 17), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `player` | integer | yes | UInt16 field of ViewCameraBookmarkMessage. |

## net.out.VoluntarilyQuitMessage

Client message VoluntarilyQuitMessage (subject 19), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `tick` | integer | yes | Int64 field of VoluntarilyQuitMessage. |

## net.out.WantsToDualBuildMessage

Client message WantsToDualBuildMessage (subject 96), before it is sent. Cancel to drop it.

Before and after the game acts (`pre=True` for before); cancelling needs `actions`; edits need `actions`.

| Field | Type | Editable | Notes |
|---|---|---|---|
| `player` | integer | yes | UInt16 field of WantsToDualBuildMessage. |
| `crossPartner` | integer | yes | UInt16 field of WantsToDualBuildMessage. |

---

[Previous: Incoming network messages](Events-Incoming-network-messages)
