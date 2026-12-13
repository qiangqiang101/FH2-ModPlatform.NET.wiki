# Game functions: States, StateMachine, SaveStates, gstate

[All game functions](Game-functions) · From the [FH2 Modding Guide](https://github.com/Trinculo54/FH2-Modding-Guide)'s symbols (MIT). A name ending in `?` is a guess.

| Address | Name |
|---|---|
| `0x17247A0` | `gstate::additive_blend::additive_blend` |
| `0x1724B10` | `gstate::additive_blend::GetTypeName?` |
| `0x1724E10` | `gstate::additive_blend::Tokenize?` |
| `0x1725600` | `gstate::aimat_ik::aimat_ik` |
| `0x1725AE0` | `gstate::aimat_ik::GetTypeName?` |
| `0x1725F80` | `gstate::aimat_ik::Tokenize?` |
| `0x171A6B0` | `gstate::anim_source::anim_source` |
| `0x171B850` | `gstate::anim_source::GetAllEvents` |
| `0x171BD50` | `gstate::anim_source::GetMorphChannelBindings` |
| `0x171C0D0` | `gstate::anim_source::GetTypeName?` |
| `0x171C3B0` | `gstate::anim_source::SampleEventOutput` |
| `0x171CC00` | `gstate::anim_source::Tokenize?` |
| `0x1727B70` | `gstate::blend::blend` |
| `0x1728350` | `gstate::blend::GetTypeName?` |
| `0x17287D0` | `gstate::blend::Tokenize?` |
| `0x171FBE0` | `gstate::blend_graph::blend_graph` |
| `0x1720000` | `gstate::blend_graph::GetAllEvents` |
| `0x1720160` | `gstate::blend_graph::GetMorphChannelBindings` |
| `0x1720330` | `gstate::blend_graph::GetTypeName?` |
| `0x1720340` | `gstate::blend_graph::SampleEventOutput` |
| `0x17205C0` | `gstate::blend_graph::Tokenize?` |
| `0x1720620` | `gstate::clamp_value::clamp_value` |
| `0x1720890` | `gstate::clamp_value::GetTypeName?` |
| `0x1720940` | `gstate::clamp_value::Tokenize?` |
| `0x1719040` | `gstate::conditional::conditional` |
| `0x17194A0` | `gstate::conditional::Tokenize?` |
| `0x1721D80` | `gstate::constant_velocity::constant_velocity` |
| `0x17220D0` | `gstate::constant_velocity::GetTypeName?` |
| `0x1722170` | `gstate::constant_velocity::Tokenize?` |
| `0x170F530` | `gstate::container::container` |
| `0x17108D0` | `gstate::container::Tokenize?` |
| `0x1722560` | `gstate::event_mixer::event_mixer` |
| `0x1722810` | `gstate::event_mixer::GetAllEvents` |
| `0x1722AC0` | `gstate::event_mixer::GetNextEvent` |
| `0x1722C00` | `gstate::event_mixer::GetTypeName?` |
| `0x1722C10` | `gstate::event_mixer::SampleEventOutput` |
| `0x1722DF0` | `gstate::event_mixer::Tokenize?` |
| `0x1723E70` | `gstate::event_renamer::event_renamer` |
| `0x1724090` | `gstate::event_renamer::GetAllEvents` |
| `0x17242A0` | `gstate::event_renamer::GetNextEvent` |
| `0x1724360` | `gstate::event_renamer::GetTypeName?` |
| `0x17244B0` | `gstate::event_renamer::SampleEventOutput` |
| `0x1724610` | `gstate::event_renamer::Tokenize?` |
| `0x1715A30` | `gstate::event_source::event_source` |
| `0x1715D30` | `gstate::event_source::GetAllEvents` |
| `0x1715E10` | `gstate::event_source::GetNextEvent` |
| `0x1715E60` | `gstate::event_source::GetTypeName?` |
| `0x1716000` | `gstate::event_source::SampleEventOutput` |
| `0x1716150` | `gstate::event_source::Tokenize?` |
| `0x1723510` | `gstate::event_triggered::event_triggered` |
| `0x17237E0` | `gstate::event_triggered::GetTypeName?` |
| `0x1723A70` | `gstate::event_triggered::Tokenize?` |
| `0x170DA50` | `gstate::GetSpecForCharacterSlot` |
| `0x17264B0` | `gstate::linear_equation::GetTypeName?` |
| `0x1726190` | `gstate::linear_equation::linear_equation` |
| `0x1726530` | `gstate::linear_equation::Tokenize?` |
| `0x1726870` | `gstate::linear_remap::GetTypeName?` |
| `0x1726590` | `gstate::linear_remap::linear_remap` |
| `0x1726AA0` | `gstate::linear_remap::Tokenize?` |
| `0x1726EE0` | `gstate::lod_protect::GetTypeName?` |
| `0x1726B80` | `gstate::lod_protect::lod_protect` |
| `0x1726F70` | `gstate::lod_protect::Tokenize?` |
| `0x1727A80` | `gstate::mask_invert::GetTypeName?` |
| `0x1727850` | `gstate::mask_invert::mask_invert` |
| `0x1727B10` | `gstate::mask_invert::Tokenize?` |
| `0x1729A80` | `gstate::mask_source::GetTypeName?` |
| `0x1729700` | `gstate::mask_source::mask_source` |
| `0x1729AB0` | `gstate::mask_source::Tokenize?` |
| `0x1729F10` | `gstate::mask_union::GetTypeName?` |
| `0x1729C60` | `gstate::mask_union::mask_union` |
| `0x172A0B0` | `gstate::mask_union::Tokenize?` |
| `0x171E7E0` | `gstate::masked_combine::GetTypeName?` |
| `0x171E220` | `gstate::masked_combine::masked_combine` |
| `0x171E9B0` | `gstate::masked_combine::Tokenize?` |
| `0x171EED0` | `gstate::mirror::GetTypeName?` |
| `0x171EA10` | `gstate::mirror::mirror` |
| `0x171F250` | `gstate::mirror::Tokenize?` |
| `0x170DB00` | `gstate::node::node` |
| `0x170F190` | `gstate::node::Tokenize?` |
| `0x1721130` | `gstate::nway_blend::GetTypeName?` |
| `0x17209A0` | `gstate::nway_blend::nway_blend` |
| `0x1721310` | `gstate::nway_blend::Tokenize?` |
| `0x1716810` | `gstate::parameters::GetTypeName?` |
| `0x17162F0` | `gstate::parameters::parameters` |
| `0x17169C0` | `gstate::parameters::Tokenize?` |
| `0x1722410` | `gstate::pose_storage::GetTypeName?` |
| `0x17221D0` | `gstate::pose_storage::pose_storage` |
| `0x17224C0` | `gstate::pose_storage::Tokenize?` |
| `0x1723DC0` | `gstate::rest_pose::GetTypeName?` |
| `0x1723B70` | `gstate::rest_pose::rest_pose` |
| `0x1723E10` | `gstate::rest_pose::Tokenize?` |
| `0x17231A0` | `gstate::scalar_compare::GetTypeName?` |
| `0x1722E50` | `gstate::scalar_compare::scalar_compare` |
| `0x1723440` | `gstate::scalar_compare::Tokenize?` |
| `0x17252D0` | `gstate::selection::GetTypeName?` |
| `0x1724E70` | `gstate::selection::selection` |
| `0x17255A0` | `gstate::selection::Tokenize?` |
| `0x17122F0` | `gstate::state_machine::GetAllEvents` |
| `0x17125E0` | `gstate::state_machine::GetMorphChannelBindings` |
| `0x1712A60` | `gstate::state_machine::GetTypeName?` |
| `0x1713680` | `gstate::state_machine::SampleEventOutput` |
| `0x1710B20` | `gstate::state_machine::state_machine` |
| `0x1713C20` | `gstate::state_machine::Tokenize?` |
| `0x1721900` | `gstate::subtree_sample::GetTypeName?` |
| `0x1721370` | `gstate::subtree_sample::subtree_sample` |
| `0x1721C70` | `gstate::subtree_sample::Tokenize?` |
| `0x171D5C0` | `gstate::timeclamp::GetAllEvents_x2` |
| `0x1728FE0` | `gstate::timeclamp::GetMorphChannelBindings_x2` |
| `0x1729050` | `gstate::timeclamp::GetNextEvent` |
| `0x1729310` | `gstate::timeclamp::GetTypeName?` |
| `0x1729320` | `gstate::timeclamp::SampleEventOutput` |
| `0x1728830` | `gstate::timeclamp::timeclamp` |
| `0x17296A0` | `gstate::timeclamp::Tokenize?` |
| `0x17272F0` | `gstate::timeselect::GetMorphChannelBindings` |
| `0x1727520` | `gstate::timeselect::GetTypeName?` |
| `0x1726FD0` | `gstate::timeselect::timeselect` |
| `0x17277F0` | `gstate::timeselect::Tokenize?` |
| `0x171D870` | `gstate::timeshift::GetNextEvent` |
| `0x171DCC0` | `gstate::timeshift::GetTypeName?` |
| `0x171DD50` | `gstate::timeshift::SampleEventOutput` |
| `0x171D020` | `gstate::timeshift::timeshift` |
| `0x171E1C0` | `gstate::timeshift::Tokenize?` |
| `0x1718D10` | `gstate::tokenized::Tokenize?` |
| `0x1718BD0` | `gstate::tokenized::tokenized` |
| `0x17197B0` | `gstate::tr_lastresort::GetTypeName?` |
| `0x1719850` | `gstate::tr_lastresort::Tokenize?` |
| `0x17195A0` | `gstate::tr_lastresort::tr_lastresort` |
| `0x1719AC0` | `gstate::tr_onconditional::GetTypeName?` |
| `0x1719B00` | `gstate::tr_onconditional::Tokenize?` |
| `0x17198B0` | `gstate::tr_onconditional::tr_onconditional` |
| `0x1719D70` | `gstate::tr_onloop::GetTypeName?` |
| `0x1719E50` | `gstate::tr_onloop::Tokenize?` |
| `0x1719B60` | `gstate::tr_onloop::tr_onloop` |
| `0x171A0C0` | `gstate::tr_onrequest::GetTypeName?` |
| `0x171A100` | `gstate::tr_onrequest::Tokenize?` |
| `0x1719EB0` | `gstate::tr_onrequest::tr_onrequest` |
| `0x171A440` | `gstate::tr_onsubloop::GetTypeName?` |
| `0x171A640` | `gstate::tr_onsubloop::Tokenize?` |
| `0x171A160` | `gstate::tr_onsubloop::tr_onsubloop` |
| `0x17157B0` | `gstate::transition::Tokenize?` |
| `0x1713DF0` | `gstate::transition::transition` |
| `0x171F710` | `gstate::twobone_ik::GetTypeName?` |
| `0x171FA10` | `gstate::twobone_ik::Tokenize?` |
| `0x171F400` | `gstate::twobone_ik::twobone_ik` |
| `0x1005770` | `SaveStates::BarnFindSpawningState::get_SpawnedInitialBarnFind_x3` |
| `0xA66070` | `SaveStates::BarnFindSpawningState::get_SpawnedIslandBarnFind_x3` |
| `0x1008720` | `SaveStates::BarnFindSpawningState::get_TimeOfInitialEvent_x4` |
| `0x107F1E0` | `SaveStates::BarnFindSpawningState::get_TimeOfLastSpawn_x3` |
| `0x13F4BE0` | `SaveStates::BarnFindSpawningState::set_SpawnedInitialBarnFind_x3` |
| `0xA69BC0` | `SaveStates::BarnFindSpawningState::set_SpawnedIslandBarnFind_x3` |
| `0x14AC370` | `SaveStates::BarnFindSpawningState::set_TimeOfInitialEvent_x4` |
| `0xA68C90` | `SaveStates::BarnFindSpawningState::set_TimeOfLastSpawn_x3` |
| `0xA66050` | `SaveStates::BarnFindState::get_MapOpenedPostSpawn_x3` |
| `0x1967C80` | `SaveStates::BarnFindState::get_RestorationTimeBonus_x2` |
| `0x89DAC0` | `SaveStates::BarnFindState::get_ShowMapElement_x2` |
| `0xA660C0` | `SaveStates::BarnFindState::get_TimePassedSinceFirstDriving` |
| `0x1B678F0` | `SaveStates::BarnFindState::get_TimePassedSinceSpawned` |
| `0xB30410` | `SaveStates::BarnFindState::get_TimePassedSinceViewMapNotification` |
| `0xA6A290` | `SaveStates::BarnFindState::set_MapOpenedPostSpawn_x3` |
| `0x14AC380` | `SaveStates::BarnFindState::set_RestorationTimeBonus_x2` |
| `0xA6A310` | `SaveStates::BarnFindState::set_ShowMapElement_x2` |
| `0xA69D90` | `SaveStates::BarnFindState::set_State_x10` |
| `0xA6A750` | `SaveStates::BarnFindState::set_TimePassedSinceFirstDriving` |
| `0x18E76B0` | `SaveStates::BarnFindState::set_TimePassedSinceSpawned` |
| `0xA6A760` | `SaveStates::BarnFindState::set_TimePassedSinceViewMapNotification` |
| `0xA5EF30` | `SaveStates::BarnFindState::ToString` |
| `0x512FE0` | `SaveStates::BucketListState::set_LastActiveForIsland_x6` |
| `0x1021940` | `SaveStates::BucketListState::set_LastNumberOfChallenges_x4` |
| `0xA65BF0` | `SaveStates::CameraState::get_Completed` |
| `0x32D2E0` | `SaveStates::CameraState::set_Completed` |
| `0xA68D70` | `SaveStates::CameraState::set_Discovered` |
| `0xA65FC0` | `SaveStates::CareerState::get_PendingFinalEvent_x2` |
| `0xA65FD0` | `SaveStates::CareerState::get_PendingFinalSlamDown_x2` |
| `0x21DFE0` | `SaveStates::CareerState::get_PendingIslandFinalEvent_x2` |
| `0xA65FE0` | `SaveStates::CareerState::get_PendingIslandFinalSlamDown` |
| `0xA67460` | `SaveStates::CareerState::get_WonSecondFinal` |
| `0xA67470` | `SaveStates::CareerState::get_WonSecondIslandFinal` |
| `0xA68CB0` | `SaveStates::CareerState::set_BlockingEventId` |
| `0x12031F0` | `SaveStates::CareerState::set_ChampionshipsPlayedCount` |
| `0x850490` | `SaveStates::CareerState::set_CurrentCampaign` |
| `0xA68D40` | `SaveStates::CareerState::set_CurrentIslandCampaign` |
| `0xA68D60` | `SaveStates::CareerState::set_DestinationSelectMode` |
| `0x1203770` | `SaveStates::CareerState::set_IslandChampionshipsPlayedCount` |
| `0x561340` | `SaveStates::CareerState::set_NumLocationsVisitedThisRoadTrip_x2` |
| `0xA69E40` | `SaveStates::CareerState::set_NumScriptedPlaythroughsCompleted_x2` |
| `0xA69F10` | `SaveStates::CareerState::set_PendingFinalEvent_x2` |
| `0xA69F20` | `SaveStates::CareerState::set_PendingFinalSlamDown_x2` |
| `0xA69D10` | `SaveStates::CareerState::set_PendingIslandFinalEvent_x2` |
| `0xA69F30` | `SaveStates::CareerState::set_PendingIslandFinalSlamDown` |
| `0xA6A280` | `SaveStates::CareerState::set_RoadTripCreatorUnlocked_x2` |
| `0x134BF90` | `SaveStates::CareerState::set_RoadTripLocation_x4` |
| `0x6F5CA0` | `SaveStates::CareerState::set_UserSelectedNextLocation_x3` |
| `0xA6BC50` | `SaveStates::CareerState::set_WonFirstFinal` |
| `0xA6BC60` | `SaveStates::CareerState::set_WonFirstIslandFinal` |
| `0xA6BC70` | `SaveStates::CareerState::set_WonSecondFinal` |
| `0xA6BC80` | `SaveStates::CareerState::set_WonSecondIslandFinal` |
| `0xA5EF60` | `SaveStates::CareerState::ToString` |
| `0xA6BF30` | `SaveStates::CarMeetState::VisitedCarMeet` |
| `0xA8E650` | `SaveStates::CurrentCarState::get_TimeDrivenInFirst` |
| `0x14AC390` | `SaveStates::CurrentCarState::set_TimeDrivenInFirst` |
| `0x17DFF20` | `SaveStates::CurrentDestinationState::get_BiggestAir` |
| `0x6654B0` | `SaveStates::CurrentDestinationState::get_NumUltimateEDrifts` |
| `0x6659D0` | `SaveStates::CurrentDestinationState::get_TimeLastVisited` |
| `0xA68CA0` | `SaveStates::CurrentDestinationState::set_BiggestAir` |
| `0xA69BA0` | `SaveStates::CurrentDestinationState::set_HighestSkillChainScore` |
| `0xA69E20` | `SaveStates::CurrentDestinationState::set_LongestDrift` |
| `0xA69E30` | `SaveStates::CurrentDestinationState::set_MostCollisionsInRace` |
| `0xA69E50` | `SaveStates::CurrentDestinationState::set_NumUltimateAirs` |
| `0xA69E60` | `SaveStates::CurrentDestinationState::set_NumUltimateBurnouts` |
| `0xA69E70` | `SaveStates::CurrentDestinationState::set_NumUltimateDrafts` |
| `0xA69E80` | `SaveStates::CurrentDestinationState::set_NumUltimateDrifts` |
| `0xA69E90` | `SaveStates::CurrentDestinationState::set_NumUltimateEDrifts` |
| `0xA69EA0` | `SaveStates::CurrentDestinationState::set_NumUltimateJTurns` |
| `0xA69EB0` | `SaveStates::CurrentDestinationState::set_NumUltimateNearMisses` |
| `0xA69EC0` | `SaveStates::CurrentDestinationState::set_NumUltimateOneEighties` |
| `0xA69ED0` | `SaveStates::CurrentDestinationState::set_NumUltimatePasses` |
| `0xA69EE0` | `SaveStates::CurrentDestinationState::set_NumUltimateSpeeds` |
| `0xA69EF0` | `SaveStates::CurrentDestinationState::set_NumUltimateTwoWheels` |
| `0xA69F00` | `SaveStates::CurrentDestinationState::set_NumUltimateWreckages` |
| `0xA6A320` | `SaveStates::CurrentDestinationState::set_SpeedTrapsAndZonesTriggered` |
| `0xA6A740` | `SaveStates::CurrentDestinationState::set_TimeLastVisited` |
| `0x506F90` | `SaveStates::DialogueSaveState::get_TimeLastPlayed` |
| `0x512570` | `SaveStates::DialogueSaveState::set_TimeLastPlayed` |
| `0xB2BC70` | `SaveStates::ForzaEconomyState::get_HorizonPromoBonusScale` |
| `0x5570E0` | `SaveStates::ForzaEconomyState::get_TokensEnabled_x2` |
| `0xB4D4A0` | `SaveStates::ForzaEconomyState::get_TombolaPrizeScale` |
| `0x89DAA0` | `SaveStates::ForzaEconomyState::get_XboxMusicEnabled_x2` |
| `0x562370` | `SaveStates::ForzaEconomyState::set_HorizonPromoBonusScale` |
| `0x562380` | `SaveStates::ForzaEconomyState::set_TokensEnabled_x2` |
| `0x562390` | `SaveStates::ForzaEconomyState::set_TombolaPrizeScale` |
| `0x89DC10` | `SaveStates::ForzaEconomyState::set_XboxMusicEnabled_x2` |
| `0xFA1410` | `SaveStates::IESaveState::get_ClubsIntroducible` |
| `0x124A840` | `SaveStates::IESaveState::get_CompletedFirstShowcase` |
| `0x99ED60` | `SaveStates::IESaveState::get_IntroducedANNA` |
| `0x1028D20` | `SaveStates::IESaveState::get_IntroducedAutoshow` |
| `0x89DAB0` | `SaveStates::IESaveState::get_IntroducedBucketlistTutorial` |
| `0x87D4F0` | `SaveStates::IESaveState::get_IntroducedCarMeets` |
| `0xF0BBF0` | `SaveStates::IESaveState::get_IntroducedDestinationHubs` |
| `0x5064C0` | `SaveStates::IESaveState::get_IntroducedDJWeather` |
| `0xA65DB0` | `SaveStates::IESaveState::get_IntroducedEventCompletion` |
| `0x89DAD0` | `SaveStates::IESaveState::get_IntroducedIslandBucketlist` |
| `0x18B4200` | `SaveStates::IESaveState::get_IntroducedIslandBucketlistReveal` |
| `0x89DAE0` | `SaveStates::IESaveState::get_IntroducedIslandBucketlistTutorial` |
| `0x98AA00` | `SaveStates::IESaveState::get_IntroducedIslandMultiplayer` |
| `0xA65DC0` | `SaveStates::IESaveState::get_IntroducedIslandPurchased` |
| `0x9630E0` | `SaveStates::IESaveState::get_IntroducedMap` |
| `0x89DAF0` | `SaveStates::IESaveState::get_IntroducedMapFilter` |
| `0x89DB00` | `SaveStates::IESaveState::get_IntroducedMontellino` |
| `0xA65C90` | `SaveStates::IESaveState::get_IntroducedMultiplayer_x2` |
| `0x3AA030` | `SaveStates::IESaveState::get_IntroducedNice` |
| `0x61C130` | `SaveStates::IESaveState::get_IntroducedRaceEncounters` |
| `0x5064D0` | `SaveStates::IESaveState::get_IntroducedRewardBoards` |
| `0x87D500` | `SaveStates::IESaveState::get_IntroducedRivals` |
| `0x89DB10` | `SaveStates::IESaveState::get_IntroducedRoadDiscovery` |
| `0x89DB20` | `SaveStates::IESaveState::get_IntroducedRoadDiscoveryUI` |
| `0xA65DD0` | `SaveStates::IESaveState::get_IntroducedRoadTripQuit` |
| `0x89DB30` | `SaveStates::IESaveState::get_IntroducedSanGimignano` |
| `0x3AA040` | `SaveStates::IESaveState::get_IntroducedSisteron` |
| `0x5E0C00` | `SaveStates::IESaveState::get_IntroducedSkills` |
| `0x98AFC0` | `SaveStates::IESaveState::get_IntroducedSkillsToken` |
| `0x89DB40` | `SaveStates::IESaveState::get_IntroducedSpeedCameras` |
| `0xA65DE0` | `SaveStates::IESaveState::get_IntroducedTimeOfDay` |
| `0x123DCB0` | `SaveStates::IESaveState::get_IntroducedWeather` |
| `0x89DB50` | `SaveStates::IESaveState::get_IntroducedXboxMusic` |
| `0x89DB60` | `SaveStates::IESaveState::get_IntroducedXboxMusicPlaylists` |
| `0xA66060` | `SaveStates::IESaveState::get_SeenMapPrompt` |
| `0x89DB70` | `SaveStates::IESaveState::get_ShownNextBlockingEventMapReveal` |
| `0x96F510` | `SaveStates::IESaveState::get_UnlockedFirstShowcase` |
| `0xA68CC0` | `SaveStates::IESaveState::set_ClubsIntroducible` |
| `0x89DC20` | `SaveStates::IESaveState::set_CompletedFirstShowcase` |
| `0x726560` | `SaveStates::IESaveState::set_IntroducedANNA` |
| `0xA69BB0` | `SaveStates::IESaveState::set_IntroducedAutoshow` |
| `0xA69BD0` | `SaveStates::IESaveState::set_IntroducedBucketlistTutorial` |
| `0xA69BE0` | `SaveStates::IESaveState::set_IntroducedCarMeets` |
| `0xA69C00` | `SaveStates::IESaveState::set_IntroducedDestinationHubs` |
| `0xA69BF0` | `SaveStates::IESaveState::set_IntroducedDJWeather` |
| `0xA69C10` | `SaveStates::IESaveState::set_IntroducedDriverLabels_x2` |
| `0xA69C20` | `SaveStates::IESaveState::set_IntroducedEventCompletion` |
| `0x18E8060` | `SaveStates::IESaveState::set_IntroducedFestival` |
| `0xA69C30` | `SaveStates::IESaveState::set_IntroducedIslandBucketlist` |
| `0xA69C40` | `SaveStates::IESaveState::set_IntroducedIslandBucketlistReveal` |
| `0xA69C50` | `SaveStates::IESaveState::set_IntroducedIslandBucketlistTutorial` |
| `0x89DC30` | `SaveStates::IESaveState::set_IntroducedIslandMultiplayer` |
| `0xA69C60` | `SaveStates::IESaveState::set_IntroducedIslandPurchased` |
| `0xA69C70` | `SaveStates::IESaveState::set_IntroducedMap` |
| `0xA69C80` | `SaveStates::IESaveState::set_IntroducedMapFilter` |
| `0xA69C90` | `SaveStates::IESaveState::set_IntroducedMontellino` |
| `0xA69B80` | `SaveStates::IESaveState::set_IntroducedMultiplayer_x2` |
| `0xA69CA0` | `SaveStates::IESaveState::set_IntroducedNice` |
| `0xA69CB0` | `SaveStates::IESaveState::set_IntroducedRaceEncounters` |
| `0xA69CC0` | `SaveStates::IESaveState::set_IntroducedRewardBoards` |
| `0xA69CD0` | `SaveStates::IESaveState::set_IntroducedRivals` |
| `0x9EF160` | `SaveStates::IESaveState::set_IntroducedRoadDiscovery` |
| `0xA69CE0` | `SaveStates::IESaveState::set_IntroducedRoadDiscoveryUI` |
| `0xA69CF0` | `SaveStates::IESaveState::set_IntroducedRoadTripQuit` |
| `0x1203200` | `SaveStates::IESaveState::set_IntroducedSaintMartin` |
| `0xA69D00` | `SaveStates::IESaveState::set_IntroducedSanGimignano` |
| `0xA69D20` | `SaveStates::IESaveState::set_IntroducedSisteron` |
| `0xA69D30` | `SaveStates::IESaveState::set_IntroducedSkills` |
| `0x6BD9B0` | `SaveStates::IESaveState::set_IntroducedSkillsToken` |
| `0xA69D40` | `SaveStates::IESaveState::set_IntroducedSpeedCameras` |
| `0xA69D50` | `SaveStates::IESaveState::set_IntroducedTimeOfDay` |
| `0xA69D60` | `SaveStates::IESaveState::set_IntroducedWeather` |
| `0xA69D70` | `SaveStates::IESaveState::set_IntroducedXboxMusic` |
| `0xA69D80` | `SaveStates::IESaveState::set_IntroducedXboxMusicPlaylists` |
| `0xA6A300` | `SaveStates::IESaveState::set_SeenMapPrompt` |
| `0x3AFD70` | `SaveStates::IESaveState::set_ShownNextBlockingEventMapReveal` |
| `0x933480` | `SaveStates::IESaveState::set_UnlockedFirstShowcase` |
| `0xA5EF00` | `SaveStates::IESaveState::ToString` |
| `0xA5EED0` | `SaveStates::IslandIESaveState::ToString` |
| `0x1657060` | `SaveStates::PlayerState::get_IslandTreasureMapPurchased` |
| `0xA65AE0` | `SaveStates::PlayerState::get_LastAnnaRecommendation` |
| `0x556810` | `SaveStates::PlayerState::get_LastTrackVisited` |
| `0x18DDCA0` | `SaveStates::PlayerState::get_PlayerFacing` |
| `0x82B110` | `SaveStates::PlayerState::get_PlayerPosition` |
| `0xA65FF0` | `SaveStates::PlayerState::get_SecondToLastAnnaRecommendation` |
| `0x4028F0` | `SaveStates::PlayerState::get_TreasureMapPurchased` |
| `0xA5EC80` | `SaveStates::PlayerState::PlayerState` |
| `0x165BFC0` | `SaveStates::PlayerState::set_IslandTreasureMapPurchased` |
| `0xA69DC0` | `SaveStates::PlayerState::set_LastAnnaRecommendation` |
| `0x10216D0` | `SaveStates::PlayerState::set_LastTrackVisited` |
| `0xA6A200` | `SaveStates::PlayerState::set_PlayerFacing` |
| `0xA6A210` | `SaveStates::PlayerState::set_PlayerPosition` |
| `0xA6A2A0` | `SaveStates::PlayerState::set_SecondToLastAnnaRecommendation` |
| `0xA6A770` | `SaveStates::PlayerState::set_TreasureMapPurchased` |
| `0xA68300` | `SaveStates::RadioState::OnEvent` |
| `0xA5ED20` | `SaveStates::RadioState::RadioState` |
| `0xA6A220` | `SaveStates::RestorePointState::set_RestorePosition` |
| `0xA618A0` | `SaveStates::SkillsState::AddSkillPoints` |
| `0xA685D0` | `SaveStates::StringArrayState::RemoveString` |
| `0xA6A720` | `SaveStates::StringArrayState::set_StringArray` |
| `0x191FD60` | `StateMachine::IsEntryFlag::IsEntryFlag` |
| `0x191FE40` | `StateMachine::ObjectListable::ObjectListable` |
| `0x191FEC0` | `StateMachine::Parameter::Parameter` |
| `0x19202A0` | `StateMachine::State::State` |
| `0x1920360` | `StateMachine::StateGroup::StateGroup` |
| `0x19203D0` | `StateMachine::StateMachineInstance::StateMachineInstance` |
| `0x915A30` | `StateMachine::TInstanceData<class AVUI::TRefCountedPtr<class StockCarCollection> >::GetType?` |
| `0x9562F0` | `StateMachine::TInstanceData<class CTimer>::GetType?` |
| `0x8B1B70` | `StateMachine::TInstanceData<class CXML4Handle>::GetType?` |
| `0x9630F0` | `StateMachine::TInstanceData<class EntityModel::GameStateMachineEventInfo * __ptr64>::GetType?` |
| `0x8B1BC0` | `StateMachine::TInstanceData<class PositionStreamingTester>::GetType?` |
| `0x237BA0` | `StateMachine::TInstanceData<class RTTI::Object>::GetType?` |
| `0x963140` | `StateMachine::TInstanceData<class RTTI::Property const * __ptr64>::GetType?` |
| `0x262A00` | `StateMachine::TInstanceData<class StateMachine::TParameter<bool>::FlaggedType>::GetType?` |
| `0x867B20` | `StateMachine::TInstanceData<class StateMachine::TParameter<class std::basic_string<char,struct std::char_traits<char>,class std::allocator<char> > >::FlaggedType>::GetType?` |
| `0x924950` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum AIOpenWorld::Data::RaceLineMode::Enum>::FlaggedType>::GetType?` |
| `0x901D40` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum AudioEngine::StingerPlaylist::Enum>::FlaggedType>::GetType?` |
| `0x901D90` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum AudioEngine::TrackPlaylist::Enum>::FlaggedType>::GetType?` |
| `0x901DE0` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum AudioEngine::TrackSampleMarker::Enum>::FlaggedType>::GetType?` |
| `0x8C7C70` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum CLobbyState::Enum>::FlaggedType>::GetType?` |
| `0x8DFC60` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum CountdownInterface::CountdownType::Enum>::FlaggedType>::GetType?` |
| `0x924810` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum CPlayerStatus::Enum>::FlaggedType>::GetType?` |
| `0x93ECE0` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum DynamicRenderMode::Enum>::FlaggedType>::GetType?` |
| `0x956340` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum EngineInputCmd>::FlaggedType>::GetType?` |
| `0x956390` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum EngineInputContexts>::FlaggedType>::GetType?` |
| `0x874C50` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum EntityModel::CameraFadeComponent::FadeType::Enum>::FlaggedType>::GetType?` |
| `0x915AD0` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum EntityModel::CarMeet::CarMeetSlotState::Enum>::FlaggedType>::GetType?` |
| `0x933250` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum EntityModel::CarSpawnModule::SpawnMode::Enum>::FlaggedType>::GetType?` |
| `0x915B70` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum EntityModel::PlayerEventContext::Enum>::FlaggedType>::GetType?` |
| `0x901C50` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum EntityModel::RadioModule::CycleDirection::Enum>::FlaggedType>::GetType?` |
| `0x933200` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum MapAnimationType::Enum>::FlaggedType>::GetType?` |
| `0x8C7CC0` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum Nerd::MatchRequester::MatchMakingState::Enum>::FlaggedType>::GetType?` |
| `0x8C7D10` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum Nerd::MatchRequester::SessionState::Enum>::FlaggedType>::GetType?` |
| `0x8D37F0` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum Nerd::RoadTripServerState::Enum>::FlaggedType>::GetType?` |
| `0x8D3840` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum Nerd::RoadTripVote::Enum>::FlaggedType>::GetType?` |
| `0x9248B0` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum PostRaceStages::Enum>::FlaggedType>::GetType?` |
| `0x901CA0` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum PrivilegeStatus::Enum>::FlaggedType>::GetType?` |
| `0x924900` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum RaceConnectivity::Enum>::FlaggedType>::GetType?` |
| `0x867B70` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum RacingAI::AITrainingThreadingMode::Enum>::FlaggedType>::GetType?` |
| `0x915BC0` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum RacingAI::Interface::PlayerType::Enum>::FlaggedType>::GetType?` |
| `0x867BC0` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum SaveStates::IESaveState::IEState::Enum>::FlaggedType>::GetType?` |
| `0x867C10` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum SaveStates::IslandIESaveState::IslandIEState::Enum>::FlaggedType>::GetType?` |
| `0x9331B0` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum States::CarHeadlightState::Enum>::FlaggedType>::GetType?` |
| `0x9632D0` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum States::CarMeetSelectionType::Enum>::FlaggedType>::GetType?` |
| `0x915B20` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum States::EventTransmissionType::Enum>::FlaggedType>::GetType?` |
| `0x8DFCB0` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum States::LocalUICountdownSource::Enum>::FlaggedType>::GetType?` |
| `0x8BE9A0` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum States::NetworkCarMeetWaitForInviteState::State::Enum>::FlaggedType>::GetType?` |
| `0x8D37A0` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum States::NetworkSetActiveSessionEntityGroup::Mode::Enum>::FlaggedType>::GetType?` |
| `0x8DFD00` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum States::NetworkSetOverrideUniverse::Mode::Enum>::FlaggedType>::GetType?` |
| `0x8DFD50` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum States::NetworkSwitchOnSessionType::Source::Enum>::FlaggedType>::GetType?` |
| `0x8ED880` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum States::NetworkWaitForSynchronisation::Type::Enum>::FlaggedType>::GetType?` |
| `0x901CF0` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum States::PrivilegeType::Enum>::FlaggedType>::GetType?` |
| `0x963320` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum States::PropertyValueComparison::Enum>::FlaggedType>::GetType?` |
| `0x915C10` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum States::RouteAssignmentMode::Enum>::FlaggedType>::GetType?` |
| `0x915C60` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum States::SetCarCampaignBucketSource::Enum>::FlaggedType>::GetType?` |
| `0x924860` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum States::SetInviteCountdown::InviteType::Enum>::FlaggedType>::GetType?` |
| `0x9332A0` | `StateMachine::TInstanceData<class StateMachine::TParameter<enum Weather::WeatherManager::Severity::Value>::FlaggedType>::GetType?` |
| `0x867AD0` | `StateMachine::TInstanceData<class StateMachine::TParameter<float>::FlaggedType>::GetType?` |
| `0x867A80` | `StateMachine::TInstanceData<class StateMachine::TParameter<int>::FlaggedType>::GetType?` |
| `0x88F860` | `StateMachine::TInstanceData<class StateMachine::TParameter<union __m128>::FlaggedType>::GetType?` |
| `0x89DB80` | `StateMachine::TInstanceData<class StateMachine::TParameter<unsigned long>::FlaggedType>::GetType?` |
| `0x1924510` | `StateMachine::TInstanceData<class StateMachine::TStateParameterValue<bool>::FlagggedType>::GetType?` |
| `0x1924420` | `StateMachine::TInstanceData<class StateMachine::TStateParameterValue<class StateMachine::State const * __ptr64>::FlagggedType>::GetType?` |
| `0x19244C0` | `StateMachine::TInstanceData<class StateMachine::TStateParameterValue<class std::basic_string<char,struct std::char_traits<char>,class std::allocator<char> > >::FlagggedType>::GetType?` |
| `0x19243D0` | `StateMachine::TInstanceData<class StateMachine::TStateParameterValue<float>::FlagggedType>::GetType?` |
| `0x1924330` | `StateMachine::TInstanceData<class StateMachine::TStateParameterValue<int>::FlagggedType>::GetType?` |
| `0x1924470` | `StateMachine::TInstanceData<class StateMachine::TStateParameterValue<union __m128>::FlagggedType>::GetType?` |
| `0x1924380` | `StateMachine::TInstanceData<class StateMachine::TStateParameterValue<unsigned long>::FlagggedType>::GetType?` |
| `0x963280` | `StateMachine::TInstanceData<class States::CarLODSwitchListener>::GetType?` |
| `0x956110` | `StateMachine::TInstanceData<class std::shared_ptr<class EntityModel::BucketListChallengeBaseComponent> >::GetType?` |
| `0x956160` | `StateMachine::TInstanceData<class std::shared_ptr<class EntityModel::BucketListModule> >::GetTypeId (or GetType?)` |
| `0x874C00` | `StateMachine::TInstanceData<class std::shared_ptr<class EntityModel::CameraFadeComponent> >::GetType?` |
| `0x478590` | `StateMachine::TInstanceData<class std::shared_ptr<class EntityModel::CarCacheModule> >::GetTypeId (or GetType?)` |
| `0x9561B0` | `StateMachine::TInstanceData<class std::shared_ptr<class EntityModel::CarMeetSlotComponent> >::GetType?` |
| `0x956200` | `StateMachine::TInstanceData<class std::shared_ptr<class EntityModel::CarMeetSlotCoordinatorComponent> >::GetType?` |
| `0x956250` | `StateMachine::TInstanceData<class std::shared_ptr<class EntityModel::CarMeetViewModelComponent> >::GetType?` |
| `0x3D3330` | `StateMachine::TInstanceData<class std::shared_ptr<class EntityModel::Component> >::GetType?` |
| `0x9562A0` | `StateMachine::TInstanceData<class std::shared_ptr<class EntityModel::CutsceneComponent> >::GetType?` |
| `0x949740` | `StateMachine::TInstanceData<class std::shared_ptr<class EntityModel::Dialogue::Status> >::GetType?` |
| `0x9496F0` | `StateMachine::TInstanceData<class std::shared_ptr<class EntityModel::HorizonRecommendsComponent> >::GetType?` |
| `0x9631E0` | `StateMachine::TInstanceData<class std::shared_ptr<class EntityModel::HUDInstructionComponent> >::GetType?` |
| `0x963230` | `StateMachine::TInstanceData<class std::shared_ptr<class EntityModel::HUDMajorNotificationComponent> >::GetType?` |
| `0x77E0D0` | `StateMachine::TInstanceData<class std::shared_ptr<class EntityModel::HUDModule> >::GetTypeId (or GetType?)` |
| `0x96F420` | `StateMachine::TInstanceData<class std::shared_ptr<class EntityModel::HUDRivalsComponent> >::GetType?` |
| `0x96F470` | `StateMachine::TInstanceData<class std::shared_ptr<class EntityModel::HUDSpeedCameraComponent> >::GetType?` |
| `0x8D3750` | `StateMachine::TInstanceData<class std::shared_ptr<class EntityModel::NetworkRoadTripDestinationDriveComponent> >::GetType?` |
| `0x8B1B20` | `StateMachine::TInstanceData<class std::shared_ptr<class EntityModel::RivalsModule> >::GetTypeId (or GetType?)` |
| `0x96F4C0` | `StateMachine::TInstanceData<class std::shared_ptr<class EntityModel::RoadTripDestinationComponent> >::GetType?` |
| `0x2629B0` | `StateMachine::TInstanceData<class std::shared_ptr<class UITransitionBinding> >::GetType?` |
| `0x915A80` | `StateMachine::TInstanceData<class std::weak_ptr<class EntityModel::HUDSatNavComponent> >::GetType?` |
| `0x901C00` | `StateMachine::TInstanceData<class TPending<bool> >::GetType?` |
| `0x885380` | `StateMachine::TInstanceData<class TPending<class TReference<struct Database::IRecordSet,struct ReferencePolicy<struct Database::IRecordSet>,struct NonThreadSafeReferencePolicy> > >::GetType?` |
| `0x8BE900` | `StateMachine::TInstanceData<class TPending<int> >::GetType?` |
| `0x8BE950` | `StateMachine::TInstanceData<class TReference<class EntityModel::NetworkCarMeetSessionLocationHelper,struct ReferencePolicy<class EntityModel::NetworkCarMeetSessionLocationHelper>,struct NonThreadSafeReferencePolicy> >::GetType?` |
| `0x9247C0` | `StateMachine::TInstanceData<class TReference<class ForzaCar,struct ReferencePolicy<class ForzaCar>,struct NonThreadSafeReferencePolicy> >::GetType?` |
| `0x963190` | `StateMachine::TInstanceData<class TReference<class IDisplayString,struct ReferencePolicy<class IDisplayString>,struct NonThreadSafeReferencePolicy> >::GetType?` |
| `0x915CB0` | `StateMachine::TInstanceData<enum EntityModel::Dialogue::DialogueContextState::Enum>::GetType?` |
| `0x93ED30` | `StateMachine::TInstanceData<enum ETransmissionType>::GetType?` |
| `0x8ED8D0` | `StateMachine::TInstanceData<enum Nerd::UiRacificationMode::Enum>::GetType?` |
| `0x9332F0` | `StateMachine::TInstanceData<enum SystemSpeechEventState::Enum>::GetType?` |
| `0x8B1AD0` | `StateMachine::TInstanceData<struct States::LoadPlayerCar::InstanceData>::GetType?` |
| `0x8BE8B0` | `StateMachine::TInstanceData<struct States::LoadUICar::InstanceData>::GetType?` |
| `0x9496A0` | `StateMachine::TInstanceData<struct States::UnloadUICar::InstanceData>::GetType?` |
| `0x263910` | `StateMachine::TParameter<bool>::ToString?` |
| `0x868510` | `StateMachine::TParameter<class std::basic_string<char,struct std::char_traits<char>,class std::allocator<char> > >::ToString?` |
| `0x8602B0` | `StateMachine::TParameter<class std::basic_string<char,struct std::char_traits<char>,class std::allocator<char> > >::TParameter<class std::basic_string<char,struct std::char_traits<char>,class std::allocator<char> > >` |
| `0x924AE0` | `StateMachine::TParameter<enum AIOpenWorld::Data::RaceLineMode::Enum>::GetType?` |
| `0x924F30` | `StateMachine::TParameter<enum AIOpenWorld::Data::RaceLineMode::Enum>::ToString?` |
| `0x901F20` | `StateMachine::TParameter<enum AudioEngine::StingerPlaylist::Enum>::GetType?` |
| `0x902830` | `StateMachine::TParameter<enum AudioEngine::StingerPlaylist::Enum>::ToString?` |
| `0x901F70` | `StateMachine::TParameter<enum AudioEngine::TrackPlaylist::Enum>::GetType?` |
| `0x902860` | `StateMachine::TParameter<enum AudioEngine::TrackPlaylist::Enum>::ToString?` |
| `0x901FC0` | `StateMachine::TParameter<enum AudioEngine::TrackSampleMarker::Enum>::GetType?` |
| `0x902890` | `StateMachine::TParameter<enum AudioEngine::TrackSampleMarker::Enum>::ToString?` |
| `0x8C7D60` | `StateMachine::TParameter<enum CLobbyState::Enum>::GetType?` |
| `0x8C8D30` | `StateMachine::TParameter<enum CLobbyState::Enum>::ToString?` |
| `0x8DFDA0` | `StateMachine::TParameter<enum CountdownInterface::CountdownType::Enum>::GetType?` |
| `0x8E1240` | `StateMachine::TParameter<enum CountdownInterface::CountdownType::Enum>::ToString?` |
| `0x9249A0` | `StateMachine::TParameter<enum CPlayerStatus::Enum>::GetType?` |
| `0x924E70` | `StateMachine::TParameter<enum CPlayerStatus::Enum>::ToString?` |
| `0x93ED80` | `StateMachine::TParameter<enum DynamicRenderMode::Enum>::GetType?` |
| `0x93F300` | `StateMachine::TParameter<enum DynamicRenderMode::Enum>::ToString?` |
| `0x9563E0` | `StateMachine::TParameter<enum EngineInputCmd>::GetType?` |
| `0x958650` | `StateMachine::TParameter<enum EngineInputCmd>::ToString?` |
| `0x956430` | `StateMachine::TParameter<enum EngineInputContexts>::GetType?` |
| `0x958680` | `StateMachine::TParameter<enum EngineInputContexts>::ToString?` |
| `0x874CA0` | `StateMachine::TParameter<enum EntityModel::CameraFadeComponent::FadeType::Enum>::GetType?` |
| `0x8778D0` | `StateMachine::TParameter<enum EntityModel::CameraFadeComponent::FadeType::Enum>::ToString?` |
| `0x915D00` | `StateMachine::TParameter<enum EntityModel::CarMeet::CarMeetSlotState::Enum>::GetType?` |
| `0x917D00` | `StateMachine::TParameter<enum EntityModel::CarMeet::CarMeetSlotState::Enum>::ToString?` |
| `0x9333E0` | `StateMachine::TParameter<enum EntityModel::CarSpawnModule::SpawnMode::Enum>::GetType?` |
| `0x934DB0` | `StateMachine::TParameter<enum EntityModel::CarSpawnModule::SpawnMode::Enum>::ToString?` |
| `0x915DA0` | `StateMachine::TParameter<enum EntityModel::PlayerEventContext::Enum>::GetType?` |
| `0x917D60` | `StateMachine::TParameter<enum EntityModel::PlayerEventContext::Enum>::ToString?` |
| `0x901E30` | `StateMachine::TParameter<enum EntityModel::RadioModule::CycleDirection::Enum>::GetType?` |
| `0x9027A0` | `StateMachine::TParameter<enum EntityModel::RadioModule::CycleDirection::Enum>::ToString?` |
| `0x933390` | `StateMachine::TParameter<enum MapAnimationType::Enum>::GetType?` |
| `0x934D80` | `StateMachine::TParameter<enum MapAnimationType::Enum>::ToString?` |
| `0x8C7DB0` | `StateMachine::TParameter<enum Nerd::MatchRequester::MatchMakingState::Enum>::GetType?` |
| `0x8C8D60` | `StateMachine::TParameter<enum Nerd::MatchRequester::MatchMakingState::Enum>::ToString?` |
| `0x8C7E00` | `StateMachine::TParameter<enum Nerd::MatchRequester::SessionState::Enum>::GetType?` |
| `0x8C8D90` | `StateMachine::TParameter<enum Nerd::MatchRequester::SessionState::Enum>::ToString?` |
| `0x8D38E0` | `StateMachine::TParameter<enum Nerd::RoadTripServerState::Enum>::GetType?` |
| `0x8D4710` | `StateMachine::TParameter<enum Nerd::RoadTripServerState::Enum>::ToString?` |
| `0x8D3930` | `StateMachine::TParameter<enum Nerd::RoadTripVote::Enum>::GetType?` |
| `0x8D4740` | `StateMachine::TParameter<enum Nerd::RoadTripVote::Enum>::ToString?` |
| `0x924A40` | `StateMachine::TParameter<enum PostRaceStages::Enum>::GetType?` |
| `0x924ED0` | `StateMachine::TParameter<enum PostRaceStages::Enum>::ToString?` |
| `0x901E80` | `StateMachine::TParameter<enum PrivilegeStatus::Enum>::GetType?` |
| `0x9027D0` | `StateMachine::TParameter<enum PrivilegeStatus::Enum>::ToString?` |
| `0x924A90` | `StateMachine::TParameter<enum RaceConnectivity::Enum>::GetType?` |
| `0x924F00` | `StateMachine::TParameter<enum RaceConnectivity::Enum>::ToString?` |
| `0x867C60` | `StateMachine::TParameter<enum RacingAI::AITrainingThreadingMode::Enum>::GetType?` |
| `0x868540` | `StateMachine::TParameter<enum RacingAI::AITrainingThreadingMode::Enum>::ToString?` |
| `0x915DF0` | `StateMachine::TParameter<enum RacingAI::Interface::PlayerType::Enum>::GetType?` |
| `0x917D90` | `StateMachine::TParameter<enum RacingAI::Interface::PlayerType::Enum>::ToString?` |
| `0x867CB0` | `StateMachine::TParameter<enum SaveStates::IESaveState::IEState::Enum>::GetType?` |
| `0x868570` | `StateMachine::TParameter<enum SaveStates::IESaveState::IEState::Enum>::ToString?` |
| `0x867D00` | `StateMachine::TParameter<enum SaveStates::IslandIESaveState::IslandIEState::Enum>::GetType?` |
| `0x8685A0` | `StateMachine::TParameter<enum SaveStates::IslandIESaveState::IslandIEState::Enum>::ToString?` |
| `0x933340` | `StateMachine::TParameter<enum States::CarHeadlightState::Enum>::GetType?` |
| `0x934D50` | `StateMachine::TParameter<enum States::CarHeadlightState::Enum>::ToString?` |
| `0x963370` | `StateMachine::TParameter<enum States::CarMeetSelectionType::Enum>::GetType?` |
| `0x9653C0` | `StateMachine::TParameter<enum States::CarMeetSelectionType::Enum>::ToString?` |
| `0x915D50` | `StateMachine::TParameter<enum States::EventTransmissionType::Enum>::GetType?` |
| `0x917D30` | `StateMachine::TParameter<enum States::EventTransmissionType::Enum>::ToString?` |
| `0x8DFDF0` | `StateMachine::TParameter<enum States::LocalUICountdownSource::Enum>::GetType?` |
| `0x8E1270` | `StateMachine::TParameter<enum States::LocalUICountdownSource::Enum>::ToString?` |
| `0x8BE9F0` | `StateMachine::TParameter<enum States::NetworkCarMeetWaitForInviteState::State::Enum>::GetType?` |
| `0x8BF630` | `StateMachine::TParameter<enum States::NetworkCarMeetWaitForInviteState::State::Enum>::ToString?` |
| `0x8D3890` | `StateMachine::TParameter<enum States::NetworkSetActiveSessionEntityGroup::Mode::Enum>::GetType?` |
| `0x8D46E0` | `StateMachine::TParameter<enum States::NetworkSetActiveSessionEntityGroup::Mode::Enum>::ToString?` |
| `0x8DFE40` | `StateMachine::TParameter<enum States::NetworkSetOverrideUniverse::Mode::Enum>::GetType?` |
| `0x8E12A0` | `StateMachine::TParameter<enum States::NetworkSetOverrideUniverse::Mode::Enum>::ToString?` |
| `0x8DFE90` | `StateMachine::TParameter<enum States::NetworkSwitchOnSessionType::Source::Enum>::GetType?` |
| `0x8E12D0` | `StateMachine::TParameter<enum States::NetworkSwitchOnSessionType::Source::Enum>::ToString?` |
| `0x8ED920` | `StateMachine::TParameter<enum States::NetworkWaitForSynchronisation::Type::Enum>::GetType?` |
| `0x8EEDD0` | `StateMachine::TParameter<enum States::NetworkWaitForSynchronisation::Type::Enum>::ToString?` |
| `0x901ED0` | `StateMachine::TParameter<enum States::PrivilegeType::Enum>::GetType?` |
| `0x902800` | `StateMachine::TParameter<enum States::PrivilegeType::Enum>::ToString?` |
| `0x9633C0` | `StateMachine::TParameter<enum States::PropertyValueComparison::Enum>::GetType?` |
| `0x9653F0` | `StateMachine::TParameter<enum States::PropertyValueComparison::Enum>::ToString?` |
| `0x915E40` | `StateMachine::TParameter<enum States::RouteAssignmentMode::Enum>::GetType?` |
| `0x917DC0` | `StateMachine::TParameter<enum States::RouteAssignmentMode::Enum>::ToString?` |
| `0x915E90` | `StateMachine::TParameter<enum States::SetCarCampaignBucketSource::Enum>::GetType?` |
| `0x917DF0` | `StateMachine::TParameter<enum States::SetCarCampaignBucketSource::Enum>::ToString?` |
| `0x9249F0` | `StateMachine::TParameter<enum States::SetInviteCountdown::InviteType::Enum>::GetType?` |
| `0x924EA0` | `StateMachine::TParameter<enum States::SetInviteCountdown::InviteType::Enum>::ToString?` |
| `0x933430` | `StateMachine::TParameter<enum Weather::WeatherManager::Severity::Value>::GetType?` |
| `0x934DE0` | `StateMachine::TParameter<enum Weather::WeatherManager::Severity::Value>::ToString?` |
| `0x8684E0` | `StateMachine::TParameter<float>::ToString?` |
| `0x8684B0` | `StateMachine::TParameter<int>::ToString?` |
| `0x88FED0` | `StateMachine::TParameter<union __m128>::ToString?` |
| `0x89E510` | `StateMachine::TParameter<unsigned long>::ToString?` |
| `0x860C90` | `StateMachine::TStateMachine<class States::GameStateBehavior>::TBehaviorInterface::TBehaviorInterface` |
| `0x191FC00` | `StateMachine::TStateParameterValue<bool>::TStateParameterValue<bool>` |
| `0x191F9F0` | `StateMachine::TStateParameterValue<class StateMachine::State const * __ptr64>::TStateParameterValue<class StateMachine::State const * __ptr64>` |
| `0x191FB50` | `StateMachine::TStateParameterValue<class std::basic_string<char,struct std::char_traits<char>,class std::allocator<char> > >::TStateParameterValue<class std::basic_string<char,struct std::char_traits<char>,class std::allocator<char> > >` |
| `0x191F940` | `StateMachine::TStateParameterValue<float>::TStateParameterValue<float>` |
| `0x191F7E0` | `StateMachine::TStateParameterValue<int>::TStateParameterValue<int>` |
| `0x191FAA0` | `StateMachine::TStateParameterValue<union __m128>::TStateParameterValue<union __m128>` |
| `0x191F890` | `StateMachine::TStateParameterValue<unsigned long>::TStateParameterValue<unsigned long>` |
| `0x8605D0` | `States::AcquireGameControl::AcquireGameControl` |
| `0x868280` | `States::AcquireGameControl::Update` |
| `0x860660` | `States::ActivateUICamera::ActivateUICamera` |
| `0x864E70` | `States::ActivateUICamera::Enter?` |
| `0x8606D0` | `States::ActivationLocationContentViewed::ActivationLocationContentViewed` |
| `0x864F80` | `States::ActivationLocationContentViewed::Enter?` |
| `0x8607D0` | `States::AddPastPauseMenuLocationSticky::AddPastPauseMenuLocationSticky` |
| `0x865120` | `States::AddPastPauseMenuLocationSticky::Enter?` |
| `0x941F50` | `States::AddSticky::AddSticky` |
| `0x945830` | `States::AddSticky::Enter?` |
| `0x860890` | `States::AdvanceIE::AdvanceIE` |
| `0x865290` | `States::AdvanceIE::Enter?` |
| `0x8608F0` | `States::AdvanceIslandIE::AdvanceIslandIE` |
| `0x865330` | `States::AdvanceIslandIE::Enter?` |
| `0x860340` | `States::AIDriversReset::AIDriversReset` |
| `0x864860` | `States::AIDriversReset::Enter?` |
| `0x8603B0` | `States::AIEnableCars::AIEnableCars` |
| `0x864A90` | `States::AIEnableCars::Enter?` |
| `0x860460` | `States::AISpeedLimitControl::AISpeedLimitControl` |
| `0x864C50` | `States::AISpeedLimitControl::Enter?` |
| `0x860560` | `States::AITrainingThreadingMode::AITrainingThreadingMode` |
| `0x864E10` | `States::AITrainingThreadingMode::Enter?` |
| `0x860950` | `States::AnyLapsCompleted::AnyLapsCompleted` |
| `0x8653D0` | `States::AnyLapsCompleted::Enter?` |
| `0x8609A0` | `States::ApplyCollisionModeFromGameOptions::ApplyCollisionModeFromGameOptions` |
| `0x865430` | `States::ApplyCollisionModeFromGameOptions::Enter?` |
| `0x8655C0` | `States::ApplyDOFToUICamera::Enter?` |
| `0x894230` | `States::ApplyFeatureStateToGame::ApplyFeatureStateToGame` |
| `0x8991B0` | `States::ApplyFeatureStateToGame::Enter?` |
| `0x865690` | `States::ApplyFeatureStateToGameForEvent::Enter?` |
| `0x860A00` | `States::ApplyFullWeatherFromServer::ApplyFullWeatherFromServer` |
| `0x865A00` | `States::ApplyFullWeatherFromServer::Enter?` |
| `0x96BF40` | `States::ApplyInitialCutsceneState::Enter?` |
| `0x894280` | `States::AreEventsHiddenForIE::AreEventsHiddenForIE` |
| `0x899D10` | `States::AreEventsHiddenForIE::Enter?` |
| `0x860A60` | `States::AreTimeAndGhostUploadsAllowed::AreTimeAndGhostUploadsAllowed` |
| `0x865B10` | `States::AreTimeAndGhostUploadsAllowed::Enter?` |
| `0x865B70` | `States::AssignDrivatarLiveriesAndTunes::Enter?` |
| `0x86CCE0` | `States::AudioBankLoad::AudioBankLoad` |
| `0x870CE0` | `States::AudioBankLoad::Enter?_x2` |
| `0x86CD50` | `States::AudioBankLoadWrapper::AudioBankLoadWrapper` |
| `0x86CDC0` | `States::AudioBankUnload::AudioBankUnload` |
| `0x86CE30` | `States::AwardCar::AwardCar` |
| `0x870E40` | `States::AwardCar::Enter?` |
| `0x86CF10` | `States::BlockPauseEntry::BlockPauseEntry` |
| `0x8710F0` | `States::BlockPauseEntry::Enter?` |
| `0x871170` | `States::BlockPauseEntryWrapper::Enter?` |
| `0x86CF80` | `States::BoolSwitch::BoolSwitch` |
| `0x8711F0` | `States::BoolSwitch::Enter?` |
| `0x942050` | `States::BoolSwitchSticky::BoolSwitchSticky` |
| `0x945990` | `States::BoolSwitchSticky::Enter?` |
| `0x871270` | `States::CacheLocationInfo::Enter?` |
| `0x86D010` | `States::CameraFade::CameraFade` |
| `0x871290` | `States::CameraFade::Enter?` |
| `0x8776B0` | `States::CameraFade::Update` |
| `0x86D130` | `States::CarBucketInstall::CarBucketInstall` |
| `0x8716A0` | `States::CarBucketInstall::Enter?` |
| `0x877780` | `States::CarBucketInstall::Update` |
| `0x871D50` | `States::CareerRaceReset::Enter?` |
| `0x9638D0` | `States::CarLODSwitchListener::OnEvent` |
| `0x86D190` | `States::CarMeetRouteStickyExists::CarMeetRouteStickyExists` |
| `0x871720` | `States::CarMeetRouteStickyExists::Enter?` |
| `0x86D1E0` | `States::CarMeetSlotContainsLocalPlayer::CarMeetSlotContainsLocalPlayer` |
| `0x871760` | `States::CarMeetSlotContainsLocalPlayer::Enter?` |
| `0x86D230` | `States::CarMeetSlotSetAnimationVisibility::CarMeetSlotSetAnimationVisibility` |
| `0x871830` | `States::CarMeetSlotSetAnimationVisibility::Enter?` |
| `0x86D290` | `States::CarMeetSlotSetLOD0Visibility::CarMeetSlotSetLOD0Visibility` |
| `0x871BF0` | `States::CarMeetSlotSetLOD0Visibility::Enter?` |
| `0x871E00` | `States::ChampionshipAutoSignUp::Enter?` |
| `0x86D2F0` | `States::ChampionshipVO::ChampionshipVO` |
| `0x871EE0` | `States::ChampionshipVO::Enter?` |
| `0x86D380` | `States::ChampionshipWon::ChampionshipWon` |
| `0x877830` | `States::ChampionshipWon::Update` |
| `0x9682B0` | `States::ChangeCutsceneBasedOnCarDriveSide::ChangeCutsceneBasedOnCarDriveSide` |
| `0x96BFC0` | `States::ChangeCutsceneBasedOnCarDriveSide::Enter?` |
| `0x9683C0` | `States::ChangeUISceneOnUIPanel::ChangeUISceneOnUIPanel` |
| `0x96C1C0` | `States::ChangeUISceneOnUIPanel::Enter?` |
| `0x872170` | `States::CleanupDrivatarDataManager::Enter?` |
| `0x8721C0` | `States::ClearGamePlayers::Enter?` |
| `0x8721E0` | `States::ClearGhosts::Enter?` |
| `0x86D3D0` | `States::ClearMulliganKeyFrames::ClearMulliganKeyFrames` |
| `0x8722D0` | `States::ClearScoreManager::Enter?` |
| `0x942110` | `States::ClearSticky::ClearSticky` |
| `0x945AD0` | `States::ClearSticky::Enter?` |
| `0x92E810` | `States::ClearTargetTimeOfDay::Enter?` |
| `0x8722F0` | `States::ClearTelemetryHudSticky::Enter?` |
| `0x872310` | `States::CloseUICarDoor::Enter?` |
| `0x968490` | `States::CommandSelected::CommandSelected` |
| `0x96C2C0` | `States::CommandSelected::Enter?` |
| `0x878EB0` | `States::CommitCurrentDestinationStats::CommitCurrentDestinationStats` |
| `0x87B6B0` | `States::CommitCurrentDestinationStats::Enter?` |
| `0x878F10` | `States::ComponentMethodCall::ComponentMethodCall` |
| `0x87B7C0` | `States::ComponentMethodCall::Enter?` |
| `0x879080` | `States::ComponentMethodCallBoolSwitch::ComponentMethodCallBoolSwitch` |
| `0x87BCF0` | `States::ComponentMethodCallBoolSwitch::Enter?` |
| `0x879220` | `States::ComponentMethodCallWrapper::ComponentMethodCallWrapper` |
| `0x87C280` | `States::ComponentMethodCallWrapper::Enter?` |
| `0x872380` | `States::ConstructClubSearchViewModel::Enter?` |
| `0x87C3A0` | `States::ConsumeCarMeetSlotNetworkCarChangeRequest::Enter?` |
| `0x973130` | `States::CutsceneGameStateBehavior::CutsceneGameStateBehavior` |
| `0x975D80` | `States::CutsceneGameStateBehavior::Enter?_x5` |
| `0x87C480` | `States::DeactivateUICamera::Enter?` |
| `0x8793E0` | `States::DeregisterCarCollidableRequest::DeregisterCarCollidableRequest` |
| `0x87D790` | `States::DeregisterCarCollidableRequest::Update` |
| `0x8794D0` | `States::DespawnTraffic::DespawnTraffic` |
| `0x87C4A0` | `States::DespawnTraffic::Enter?` |
| `0x8723B0` | `States::DestroyClubSearchViewModel::Enter?` |
| `0x879580` | `States::DetectCarHandedness::DetectCarHandedness` |
| `0x87D8F0` | `States::DetectCarHandedness::Update` |
| `0x8796A0` | `States::DetermineBootType::DetermineBootType` |
| `0x87C650` | `States::DetermineBootType::Enter?` |
| `0x8797A0` | `States::DevLogMessage::DevLogMessage` |
| `0x975E20` | `States::DisableCutsceneRenderModeModificationWrapper::Enter?` |
| `0x87FC80` | `States::DisableLocalPlayerCarGriefing::DisableLocalPlayerCarGriefing` |
| `0x882210` | `States::DisableLocalPlayerCarGriefing::Enter?` |
| `0x8822B0` | `States::DisableMicroSaveWrapper::Enter?` |
| `0x860AB0` | `States::DisableMixerSnapshotWrapper::DisableMixerSnapshotWrapper` |
| `0x8823C0` | `States::DisablePlayerCarControlsWrapper::Enter?` |
| `0x882420` | `States::DisableSpawningWrapper::Enter?` |
| `0x87FCE0` | `States::DoesChampionshipContainRaceMode::DoesChampionshipContainRaceMode` |
| `0x882510` | `States::DoesChampionshipContainRaceMode::Enter?` |
| `0x885540` | `States::DoesChampionshipContainRaceMode::Update` |
| `0x87FE10` | `States::DoesEntityExist::DoesEntityExist` |
| `0x882720` | `States::DoesEntityExist::Enter?` |
| `0x975E60` | `States::DoHandOfGodTeleport::Enter?` |
| `0x87FEC0` | `States::DownloadChampionshipDrivatars::DownloadChampionshipDrivatars` |
| `0x882830` | `States::DownloadChampionshipDrivatars::Enter?` |
| `0x87FF70` | `States::DownloadIslandIEDrivatars::DownloadIslandIEDrivatars` |
| `0x882BB0` | `States::DownloadIslandIEDrivatars::Enter?` |
| `0x885710` | `States::DownloadIslandIEDrivatars::Update` |
| `0x882CA0` | `States::DrivatarUpdate::Enter?` |
| `0x968500` | `States::EnableCommand::EnableCommand` |
| `0x96C490` | `States::EnableCommand::Enter?` |
| `0x973270` | `States::EnableCutsceneRenderMode::EnableCutsceneRenderMode` |
| `0x9760A0` | `States::EnableCutsceneRenderMode::Enter?` |
| `0x880030` | `States::EnableFastAndClean::EnableFastAndClean` |
| `0x8833C0` | `States::EnableFastAndClean::Enter?` |
| `0x880090` | `States::EnableFastTravel::EnableFastTravel` |
| `0x883510` | `States::EnableFastTravel::Enter?` |
| `0x8800F0` | `States::EnableFeature::EnableFeature` |
| `0x883660` | `States::EnableFeature::Enter?` |
| `0x880190` | `States::EnableFeatureToggle::EnableFeatureToggle` |
| `0x8838C0` | `States::EnableFeatureToggle::Enter?` |
| `0x9732D0` | `States::EnableHandOfGod::EnableHandOfGod` |
| `0x976110` | `States::EnableHandOfGod::Enter?` |
| `0x973330` | `States::EnableLoopPoint::EnableLoopPoint` |
| `0x976280` | `States::EnableLoopPoint::Enter?` |
| `0x860B20` | `States::EnableMixerSnapshot::EnableMixerSnapshot` |
| `0x865C70` | `States::EnableMixerSnapshot::Enter?` |
| `0x860BC0` | `States::EnableMixerSnapshotAlternate::EnableMixerSnapshotAlternate` |
| `0x865D80` | `States::EnableMixerSnapshotAlternate::Enter?` |
| `0x860C20` | `States::EnableMixerSnapshotWrapper::EnableMixerSnapshotWrapper` |
| `0x880280` | `States::EnableMulligans::EnableMulligans` |
| `0x883BC0` | `States::EnableMulligans::Enter?` |
| `0x883C50` | `States::EnablePostRaceAnimationSkipManager::Enter?` |
| `0x8802E0` | `States::EnableRestorePoint::EnableRestorePoint` |
| `0x883D10` | `States::EnableRestorePoint::Enter?` |
| `0x888C80` | `States::EnableRumble::EnableRumble` |
| `0x88C930` | `States::EnableRumble::Enter?_x2` |
| `0x888CE0` | `States::EnableRumbleWrapper::EnableRumbleWrapper` |
| `0x888D50` | `States::EnableScoreboardManager::EnableScoreboardManager` |
| `0x88C9B0` | `States::EnableScoreboardManager::Enter?` |
| `0x888DB0` | `States::EnableSkills::EnableSkills` |
| `0x88CA10` | `States::EnableSkills::Enter?` |
| `0x888E10` | `States::EnableSystemReservation::EnableSystemReservation` |
| `0x88CB20` | `States::EnableSystemReservation::Enter?` |
| `0x880340` | `States::EnableThumbnailManagerWrapper::EnableThumbnailManagerWrapper` |
| `0x883E40` | `States::EnableThumbnailManagerWrapper::Enter?` |
| `0x888EE0` | `States::EnableTrackStreaming::EnableTrackStreaming` |
| `0x88CC00` | `States::EnableTrackStreaming::Enter?` |
| `0x88CC90` | `States::EnableTrafficLoading::Enter?` |
| `0x888F40` | `States::EnableWeatherAutoChange::EnableWeatherAutoChange` |
| `0x88CD80` | `States::EnableWeatherAutoChange::Enter?` |
| `0x888FA0` | `States::EnableWorldConstrainer::EnableWorldConstrainer` |
| `0x88CE70` | `States::EnableWorldConstrainer::Enter?` |
| `0x88CF40` | `States::EndTimeOfDayNetworkSync::Enter?` |
| `0x976390` | `States::FireUIEventOnUIPanel::Enter?` |
| `0x9733E0` | `States::FireUIEventOnUIPanel::FireUIEventOnUIPanel` |
| `0x889040` | `States::FirstRoadTripDestinationVisited::FirstRoadTripDestinationVisited` |
| `0x88FB30` | `States::FirstRoadTripDestinationVisited::Update` |
| `0x88CF70` | `States::ForceFocusCarCubemapPositionWrapper::Enter?` |
| `0x889090` | `States::ForceFocusCarCubemapPositionWrapper::ForceFocusCarCubemapPositionWrapper` |
| `0x88D200` | `States::FreeRoamCarMeetVO::Enter?` |
| `0x889100` | `States::GameControlWrapper::GameControlWrapper` |
| `0x88FC70` | `States::GameControlWrapper::Update` |
| `0x889200` | `States::GameStateBehavior::GameStateBehavior` |
| `0x860DD0` | `States::GameStateMachine::Instance::Instance` |
| `0x88D370` | `States::GetBucketListConnectivity::Enter?` |
| `0x889230` | `States::GetBucketListConnectivity::GetBucketListConnectivity` |
| `0x88D4A0` | `States::GetInCurrentGarageCar::Enter?` |
| `0x8892E0` | `States::GetInCurrentGarageCar::GetInCurrentGarageCar` |
| `0x865F30` | `States::GetRaceConnectivity::Enter?` |
| `0x860D70` | `States::GetRaceConnectivity::GetRaceConnectivity` |
| `0x88D580` | `States::GetRacePosition::Enter?` |
| `0x889340` | `States::GetRacePosition::GetRacePosition` |
| `0x88D6C0` | `States::GetRival::Enter?` |
| `0x88D7B0` | `States::HasAttemptedBucketList::Enter?` |
| `0x889410` | `States::HasAttemptedBucketList::HasAttemptedBucketList` |
| `0x8894A0` | `States::HasAvailableGarageCar::HasAvailableGarageCar` |
| `0x88D8E0` | `States::HasBeatenRival::Enter?` |
| `0x889540` | `States::HasBeatenRival::HasBeatenRival` |
| `0x88D970` | `States::HasCareerEventBeenCompleted::Enter?` |
| `0x889590` | `States::HasCareerEventBeenCompleted::HasCareerEventBeenCompleted` |
| `0x88FD50` | `States::HasDemoStartTimerElapsed::Update` |
| `0x899D40` | `States::HasLocalPlayerWonRace::Enter?` |
| `0x8942D0` | `States::HasLocalPlayerWonRace::HasLocalPlayerWonRace` |
| `0x899DB0` | `States::HasPlayerJustUnlockedFinal::Enter?` |
| `0x894320` | `States::HasPlayerJustUnlockedFinal::HasPlayerJustUnlockedFinal` |
| `0x899EB0` | `States::HasVoiceOverBeenHeard::Enter?` |
| `0x8943B0` | `States::HasVoiceOverBeenHeard::HasVoiceOverBeenHeard` |
| `0x899F50` | `States::HideActiveHudInstruction::Enter?` |
| `0x894450` | `States::HideActiveHudInstruction::HideActiveHudInstruction` |
| `0x89A0B0` | `States::HideEventsForIE::Enter?` |
| `0x8944D0` | `States::HideEventsForIE::HideEventsForIE` |
| `0x89A110` | `States::HideGhosts::Enter?` |
| `0x90F790` | `States::HideSatNavDestinationHUDWrapper::Enter?` |
| `0x9088F0` | `States::HideSatNavDestinationHUDWrapper::HideSatNavDestinationHUDWrapper` |
| `0x89A140` | `States::IEEnableSpeedCameras::Enter?` |
| `0x89A2F0` | `States::InitialiseDrivatarCacheFromProfile::Enter?` |
| `0x89A340` | `States::InstantSpawnTraffic::Enter?` |
| `0x894530` | `States::InstantSpawnTraffic::InstantSpawnTraffic` |
| `0x89A520` | `States::IsAtExactChampionshipProgress::Enter?` |
| `0x8945C0` | `States::IsAtExactChampionshipProgress::IsAtExactChampionshipProgress` |
| `0x8946A0` | `States::IsCarChampionshipComplete::IsCarChampionshipComplete` |
| `0x89DF00` | `States::IsCarChampionshipComplete::Update` |
| `0x8947D0` | `States::IsCareerEvent::IsCareerEvent` |
| `0x89DFA0` | `States::IsCareerEvent::Update` |
| `0x89A960` | `States::IsCareerNextEventBlocking::Enter?` |
| `0x894820` | `States::IsCareerNextEventBlocking::IsCareerNextEventBlocking` |
| `0x89A780` | `States::IsCarMakeInGarage::Enter?` |
| `0x8946F0` | `States::IsCarMakeInGarage::IsCarMakeInGarage` |
| `0x89A850` | `States::IsCarMeetSlotCoordinatorEnabled::Enter?` |
| `0x894780` | `States::IsCarMeetSlotCoordinatorEnabled::IsCarMeetSlotCoordinatorEnabled` |
| `0x89AB50` | `States::IsCurrentCarEligibleForRace::Enter?` |
| `0x8948D0` | `States::IsCurrentCarEligibleForRace::IsCurrentCarEligibleForRace` |
| `0x89AC50` | `States::IsCurrentCarInChildBucketSticky::Enter?` |
| `0x894930` | `States::IsCurrentCarInChildBucketSticky::IsCurrentCarInChildBucketSticky` |
| `0x9734B0` | `States::IsCutsceneLoaded::IsCutsceneLoaded` |
| `0x9789B0` | `States::IsCutsceneLoaded::Update` |
| `0x894990` | `States::IsE3::IsE3` |
| `0x89DFE0` | `States::IsE3::Update` |
| `0x8949E0` | `States::IsEventStartRadioOnGo::IsEventStartRadioOnGo` |
| `0x89E020` | `States::IsEventStartRadioOnGo::Update` |
| `0x894A30` | `States::IsEventTimeout::IsEventTimeout` |
| `0x89E100` | `States::IsEventTimeout::Update` |
| `0x89AE40` | `States::IsFeatureIntroducedForIE::Enter?` |
| `0x894A80` | `States::IsFeatureIntroducedForIE::IsFeatureIntroducedForIE` |
| `0x8A3C60` | `States::IsFeatureIntroducedForIslandIE::Enter?` |
| `0x8A0E30` | `States::IsFeatureIntroducedForIslandIE::IsFeatureIntroducedForIslandIE` |
| `0x89AED0` | `States::IsFinalRoadtripDestination::Enter?` |
| `0x894B20` | `States::IsFinalRoadtripDestination::IsFinalRoadtripDestination` |
| `0x894B70` | `States::IsFinalSlamDownPending::IsFinalSlamDownPending` |
| `0x89E1D0` | `States::IsFinalSlamDownPending::Update` |
| `0x894BF0` | `States::IsFirstCarMeetComplete::IsFirstCarMeetComplete` |
| `0x89E380` | `States::IsFirstCarMeetComplete::Update` |
| `0x89AF30` | `States::IsFirstFinalComplete::Enter?` |
| `0x894C40` | `States::IsFirstFinalComplete::IsFirstFinalComplete` |
| `0x89B070` | `States::IsFirstFinalUnlocked::Enter?` |
| `0x894C90` | `States::IsFirstFinalUnlocked::IsFirstFinalUnlocked` |
| `0x894CE0` | `States::IsFirstShowcaseComplete::IsFirstShowcaseComplete` |
| `0x89E3C0` | `States::IsFirstShowcaseComplete::Update` |
| `0x89B120` | `States::IsFirstShowcaseEvent::Enter?` |
| `0x894D30` | `States::IsFirstShowcaseEvent::IsFirstShowcaseEvent` |
| `0x89B1B0` | `States::IsGarageCarEligibleForRace::Enter?` |
| `0x894D80` | `States::IsGarageCarEligibleForRace::IsGarageCarEligibleForRace` |
| `0x976490` | `States::IsHandOfGodMessageNeeded::Enter?` |
| `0x973510` | `States::IsHandOfGodMessageNeeded::IsHandOfGodMessageNeeded` |
| `0x976550` | `States::IsHandOfGodTargetFar::Enter?` |
| `0x973570` | `States::IsHandOfGodTargetFar::IsHandOfGodTargetFar` |
| `0x894DE0` | `States::IsIEAtState::IsIEAtState` |
| `0x89E400` | `States::IsIEAtState::Update` |
| `0x894E70` | `States::IsIEComplete::IsIEComplete` |
| `0x89E490` | `States::IsIEComplete::Update` |
| `0x8A3CF0` | `States::IsIGNDemo::Enter?` |
| `0x8A0ED0` | `States::IsIGNDemo::IsIGNDemo` |
| `0x8A1000` | `States::IsInfectedGame::IsInfectedGame` |
| `0x8A6160` | `States::IsInfectedGame::Update` |
| `0x8A0F20` | `States::IsInGarageCar::IsInGarageCar` |
| `0x8A3D30` | `States::IsInRivalsEvent::Enter?` |
| `0x8A0F70` | `States::IsInRivalsEvent::IsInRivalsEvent` |
| `0x8A3E00` | `States::IsInstallInProgress::Enter?` |
| `0x8A1050` | `States::IsInstallInProgress::IsInstallInProgress` |
| `0x8A3F80` | `States::IsIslandEntitled::Enter?` |
| `0x8A10F0` | `States::IsIslandEntitled::IsIslandEntitled` |
| `0x8A1140` | `States::IsIslandIEComplete::IsIslandIEComplete` |
| `0x8A6190` | `States::IsIslandIEComplete::Update` |
| `0x8A1190` | `States::IsIslandIEState::IsIslandIEState` |
| `0x8A61D0` | `States::IsIslandIEState::Update` |
| `0x8A3FB0` | `States::IsIslandInstalled::Enter?` |
| `0x8A1220` | `States::IsIslandInstalled::IsIslandInstalled` |
| `0x8A1270` | `States::IsKingGame::IsKingGame` |
| `0x8A6260` | `States::IsKingGame::Update` |
| `0x8A4390` | `States::IslandIEApplyFeatureStateToGame::Enter?` |
| `0x8A12C0` | `States::IsLoadingManagerBusy::IsLoadingManagerBusy` |
| `0x8A6290` | `States::IsLoadingManagerBusy::Update` |
| `0x8A3FE0` | `States::IsLocalPlayerGuest::Enter?` |
| `0x8A1310` | `States::IsLocalPlayerGuest::IsLocalPlayerGuest` |
| `0x860E10` | `States::IsMixerSnapshotAlternate::IsMixerSnapshotAlternate` |
| `0x868390` | `States::IsMixerSnapshotAlternate::Update` |
| `0x8A1360` | `States::IsNewWristbandAwarded::IsNewWristbandAwarded` |
| `0x8A62D0` | `States::IsNewWristbandAwarded::Update` |
| `0x8A40F0` | `States::IsP2PRace::Enter?` |
| `0x8A13B0` | `States::IsP2PRace::IsP2PRace` |
| `0x8A4140` | `States::IsPanamaEntitled::Enter?` |
| `0x8A1400` | `States::IsPanamaEntitled::IsPanamaEntitled` |
| `0x8A1450` | `States::IsPlaygroundGame::IsPlaygroundGame` |
| `0x8A63A0` | `States::IsPlaygroundGame::Update_x2` |
| `0x8A4200` | `States::IsRivalsAccessible::Enter?` |
| `0x8A14F0` | `States::IsRivalsAccessible::IsRivalsAccessible` |
| `0x8A4170` | `States::IsRivalSelf::Enter?` |
| `0x8A14A0` | `States::IsRivalSelf::IsRivalSelf` |
| `0x8A4240` | `States::IsRivalsFromMessage::Enter?` |
| `0x8A1540` | `States::IsRivalsFromMessage::IsRivalsFromMessage` |
| `0x8A1590` | `States::IsRivalsMenuShowcaseEvent::IsRivalsMenuShowcaseEvent` |
| `0x8A63D0` | `States::IsRivalsMenuShowcaseEvent::Update` |
| `0x8A15E0` | `States::IsRoadTripAtFestival::IsRoadTripAtFestival` |
| `0x8A6460` | `States::IsRoadTripAtFestival::Update` |
| `0x8A42D0` | `States::IsRoadTripCreatorMode::Enter?` |
| `0x8A1630` | `States::IsRoadTripCreatorMode::IsRoadTripCreatorMode` |
| `0x8A4320` | `States::IsRoadTripDestinationFestival::Enter?` |
| `0x8A1680` | `States::IsRoadTripDestinationFestival::IsRoadTripDestinationFestival` |
| `0x8A9710` | `States::IsRoadTripPlaythroughComplete::IsRoadTripPlaythroughComplete` |
| `0x8B1E30` | `States::IsRoadTripPlaythroughComplete::Update` |
| `0x8AD390` | `States::IsScoreboardAccessible::Enter?` |
| `0x8A9760` | `States::IsScoreboardAccessible::IsScoreboardAccessible` |
| `0x8AD3D0` | `States::IsSecondFinal::Enter?` |
| `0x8A97B0` | `States::IsSecondFinal::IsSecondFinal` |
| `0x8A9800` | `States::IsSecondFinalComplete::IsSecondFinalComplete` |
| `0x8B1E80` | `States::IsSecondFinalComplete::Update` |
| `0x894EC0` | `States::IsSecondShowcaseComplete::IsSecondShowcaseComplete` |
| `0x89E4D0` | `States::IsSecondShowcaseComplete::Update` |
| `0x8A9850` | `States::IsShowcaseEvent::IsShowcaseEvent` |
| `0x8B1FD0` | `States::IsShowcaseEvent::Update` |
| `0x8A98E0` | `States::IsSpeedCameraTargetOverridden::IsSpeedCameraTargetOverridden` |
| `0x8B2100` | `States::IsSpeedCameraTargetOverridden::Update` |
| `0x8AD480` | `States::IsStreamingReadyAroundPos::Enter?` |
| `0x8A9930` | `States::IsStreamingReadyAroundPos::IsStreamingReadyAroundPos` |
| `0x8B2200` | `States::IsStreamingReadyAroundPos::Update` |
| `0x8A9A10` | `States::IsTelemetryHudEnabled::IsTelemetryHudEnabled` |
| `0x8B2280` | `States::IsTelemetryHudEnabled::Update` |
| `0x8A9A60` | `States::IsTombolaEnabled::IsTombolaEnabled` |
| `0x8B2400` | `States::IsTombolaEnabled::Update` |
| `0x8BA360` | `States::IsUICarPlayerCar::Enter?` |
| `0x8B6340` | `States::IsUICarPlayerCar::IsUICarPlayerCar` |
| `0x89B2B0` | `States::IsXboxMusicAccessible::Enter?` |
| `0x894F10` | `States::IsXboxMusicAccessible::IsXboxMusicAccessible` |
| `0x89B2F0` | `States::IsXboxMusicSubscriber::Enter?` |
| `0x894F60` | `States::IsXboxMusicSubscriber::IsXboxMusicSubscriber` |
| `0x976780` | `States::JumpToCutsceneBookmark::Enter?` |
| `0x973600` | `States::JumpToCutsceneBookmark::JumpToCutsceneBookmark` |
| `0x8AD5F0` | `States::LaunchURI::Enter?` |
| `0x8A9AB0` | `States::LaunchURI::LaunchURI` |
| `0x976890` | `States::LoadCutscene::Enter?` |
| `0x8AECE0` | `States::LoadedEnoughCarsForRaceActivation::Enter?` |
| `0x8AA1C0` | `States::LoadedEnoughCarsForRaceActivation::LoadedEnoughCarsForRaceActivation` |
| `0x8AD6A0` | `States::LoadEntityGroup::Enter?` |
| `0x8A9B50` | `States::LoadEntityGroup::LoadEntityGroup` |
| `0x8ADA70` | `States::LoadFestivalCars::Enter?` |
| `0x8A9C80` | `States::LoadFestivalCars::LoadFestivalCars` |
| `0x8ADDC0` | `States::LoadFestivalCarsForIECarSelect::Enter?` |
| `0x8ADFB0` | `States::LoadHomespace::Enter?` |
| `0x8A9D10` | `States::LoadHomespace::LoadHomespace` |
| `0x8AE030` | `States::LoadInitialFestivalCars::Enter?` |
| `0x8A9D70` | `States::LoadInitialFestivalCars::LoadInitialFestivalCars` |
| `0x8AE120` | `States::LoadInitialTrafficCars::Enter?` |
| `0x8A9DD0` | `States::LoadInitialTrafficCars::LoadInitialTrafficCars` |
| `0x8AE210` | `States::LoadIntoRivalsEvent::Enter?` |
| `0x8A9E30` | `States::LoadIntoRivalsEvent::LoadIntoRivalsEvent` |
| `0x8B2540` | `States::LoadIntoRivalsEvent::Update` |
| `0x8AE2A0` | `States::LoadLOD0ForCarSelect::Enter?` |
| `0x8A9EA0` | `States::LoadLOD0ForCarSelect::LoadLOD0ForCarSelect` |
| `0x8AE650` | `States::LoadMapProfileResources::Enter?` |
| `0x8AE700` | `States::LoadNavigationWorld::Enter?` |
| `0x8A9F00` | `States::LoadNavigationWorld::LoadNavigationWorld` |
| `0x8AE8E0` | `States::LoadPlayerCar::Enter?` |
| `0x8A9FB0` | `States::LoadPlayerCar::LoadPlayerCar` |
| `0x8AA030` | `States::LoadTestCarPlacement::LoadTestCarPlacement` |
| `0x8AEC00` | `States::LoadTriggerZone::Enter?` |
| `0x8AA0C0` | `States::LoadTriggerZone::LoadTriggerZone` |
| `0x8B2610` | `States::LoadTriggerZone::Update` |
| `0x8BA440` | `States::LoadUICar::Enter?` |
| `0x8B63A0` | `States::LoadUICar::LoadUICar` |
| `0x8B6400` | `States::LocationCountCheck::LocationCountCheck` |
| `0x8BED30` | `States::LocationCountCheck::Update` |
| `0x8BA790` | `States::LockMapOpen::Enter?` |
| `0x8B64C0` | `States::LockMapOpen::LockMapOpen` |
| `0x8BA810` | `States::MarkVoiceOverAsHeard::Enter?` |
| `0x8B6520` | `States::MarkVoiceOverAsHeard::MarkVoiceOverAsHeard` |
| `0x8BA890` | `States::ModuleMethodCall::Enter?` |
| `0x8B6590` | `States::ModuleMethodCall::ModuleMethodCall` |
| `0x8BA9B0` | `States::ModuleMethodCallBoolSwitch::Enter?` |
| `0x8B6690` | `States::ModuleMethodCallBoolSwitch::ModuleMethodCallBoolSwitch` |
| `0x8BEF10` | `States::MultiCarLoading::Enter? (or Update)` |
| `0x8BAB10` | `States::NavigationInitialRouteDirection::Enter?` |
| `0x8B67C0` | `States::NavigationInitialRouteDirection::NavigationInitialRouteDirection` |
| `0x8BB000` | `States::NetworBlockMatchmakingSessionJoinWrapper::Enter?` |
| `0x8B6910` | `States::NetworkAnyRemoteConsolesParticipatingInRace::NetworkAnyRemoteConsolesParticipatingInRace` |
| `0x8BEF30` | `States::NetworkAnyRemoteConsolesParticipatingInRace::Update` |
| `0x8B6960` | `States::NetworkAnyRemoteConsolesReady::NetworkAnyRemoteConsolesReady` |
| `0x8BEF70` | `States::NetworkAnyRemoteConsolesReady::Update` |
| `0x8BB0B0` | `States::NetworkApplyFeatureStateToGame::Enter?` |
| `0x8B69C0` | `States::NetworkApplyFeatureStateToGame::NetworkApplyFeatureStateToGame` |
| `0x8BBBB0` | `States::NetworkCalculateParentBucketForCarMeet::Enter?` |
| `0x8B6A20` | `States::NetworkCalculateParentBucketForCarMeet::NetworkCalculateParentBucketForCarMeet` |
| `0x8BBCE0` | `States::NetworkCancelMatchmaking::Enter?` |
| `0x8BBD10` | `States::NetworkCarMeetSetOnlineRouteSticky::Enter?` |
| `0x8B6B10` | `States::NetworkCarMeetSetOnlineRouteSticky::NetworkCarMeetSetOnlineRouteSticky` |
| `0x8BEFF0` | `States::NetworkCarMeetSetOnlineRouteSticky::Update` |
| `0x8BBE70` | `States::NetworkCarMeetSwitchRoute::Enter?` |
| `0x8B6B90` | `States::NetworkCarMeetWaitForInviteState::NetworkCarMeetWaitForInviteState` |
| `0x8BF230` | `States::NetworkCarMeetWaitForInviteState::Update` |
| `0x8BC000` | `States::NetworkCreateGameParty::Enter?` |
| `0x8B6C80` | `States::NetworkDoesSessionHaveAtLeastXPlayers::NetworkDoesSessionHaveAtLeastXPlayers` |
| `0x8BF340` | `States::NetworkDoesSessionHaveAtLeastXPlayers::Update` |
| `0x8BC020` | `States::NetworkDropLeadership::Enter?` |
| `0x8BC0A0` | `States::NetworkFinaliseSessionEntry::Enter?` |
| `0x8BC120` | `States::NetworkFireStartMatchmakingEvent::Enter?` |
| `0x8B6D20` | `States::NetworkFireStartMatchmakingEvent::NetworkFireStartMatchmakingEvent` |
| `0x8B6E20` | `States::NetworkForceLocalCarToPrivateUniverseWrapper::NetworkForceLocalCarToPrivateUniverseWrapper` |
| `0x8BF520` | `States::NetworkForceLocalCarToPrivateUniverseWrapper::Update` |
| `0x8B6E80` | `States::NetworkGamePartyHasGameSession::NetworkGamePartyHasGameSession` |
| `0x8BF580` | `States::NetworkGamePartyHasGameSession::Update` |
| `0x8C5570` | `States::NetworkGetGameOptionsOwnership::Enter?` |
| `0x8C2620` | `States::NetworkGetGameOptionsOwnership::NetworkGetGameOptionsOwnership` |
| `0x8C8030` | `States::NetworkGetGameOptionsOwnership::Update` |
| `0x8C2670` | `States::NetworkGetSessionPrivacy::NetworkGetSessionPrivacy` |
| `0x8C80C0` | `States::NetworkGetSessionPrivacy::Update` |
| `0x8C55D0` | `States::NetworkHasAcceptedSessionInvite::Enter?` |
| `0x8C26C0` | `States::NetworkHasAcceptedSessionInvite::NetworkHasAcceptedSessionInvite` |
| `0x8C5750` | `States::NetworkInitializeMatchRequester::Enter?` |
| `0x8C2740` | `States::NetworkInitializeMatchRequester::NetworkInitializeMatchRequester` |
| `0x8C8150` | `States::NetworkInitializeMatchRequester::Update` |
| `0x8C2810` | `States::NetworkIsAnyRemotePlayerLeader::NetworkIsAnyRemotePlayerLeader` |
| `0x8C8200` | `States::NetworkIsAnyRemotePlayerLeader::Update` |
| `0x8C2860` | `States::NetworkIsConnectedToServer::NetworkIsConnectedToServer` |
| `0x8C8310` | `States::NetworkIsConnectedToServer::Update` |
| `0x8C28B0` | `States::NetworkIsInGameParty::NetworkIsInGameParty` |
| `0x8C8350` | `States::NetworkIsInGameParty::Update` |
| `0x8C2900` | `States::NetworkIsInSession::NetworkIsInSession` |
| `0x8C8390` | `States::NetworkIsInSession::Update` |
| `0x8C2950` | `States::NetworkIsLocalPlayerDNF::NetworkIsLocalPlayerDNF` |
| `0x8C83D0` | `States::NetworkIsLocalPlayerDNF::Update` |
| `0x8C29A0` | `States::NetworkIsLocalPlayerLeader::NetworkIsLocalPlayerLeader` |
| `0x8C8490` | `States::NetworkIsLocalPlayerLeader::Update` |
| `0x8C5A10` | `States::NetworkIsMatchmaking::Enter?` |
| `0x8C29F0` | `States::NetworkIsMatchmaking::NetworkIsMatchmaking` |
| `0x8C2A70` | `States::NetworkIsMatchmakingSessionJoinBlocked::NetworkIsMatchmakingSessionJoinBlocked` |
| `0x8C8500` | `States::NetworkIsMatchmakingSessionJoinBlocked::Update` |
| `0x8C2AD0` | `States::NetworkIsOnlineRace::NetworkIsOnlineRace` |
| `0x8C8670` | `States::NetworkIsOnlineRace::Update` |
| `0x8C5B70` | `States::NetworkIsPartyMatchmaking::Enter?` |
| `0x8C2B20` | `States::NetworkIsPartyMatchmaking::NetworkIsPartyMatchmaking` |
| `0x8C2B70` | `States::NetworkIsPlayerCarValidForEvent::NetworkIsPlayerCarValidForEvent` |
| `0x8C86B0` | `States::NetworkIsPlayerCarValidForEvent::Update_x2` |
| `0x8C2BC0` | `States::NetworkIsServerInRace::NetworkIsServerInRace` |
| `0x8C8800` | `States::NetworkIsServerInRace::Update` |
| `0x8C2C10` | `States::NetworkIsServerRaceReady::NetworkIsServerRaceReady` |
| `0x8C8850` | `States::NetworkIsServerRaceReady::Update` |
| `0x8C2C70` | `States::NetworkIsTeamRace::NetworkIsTeamRace` |
| `0x8C88D0` | `States::NetworkIsTeamRace::Update` |
| `0x8C5BB0` | `States::NetworkJoinGamePartyGameSession::Enter?` |
| `0x8C2CC0` | `States::NetworkJoinGamePartyGameSession::NetworkJoinGamePartyGameSession` |
| `0x8C5D80` | `States::NetworkJoinMatch::Enter?` |
| `0x8C2D10` | `States::NetworkJoinMatch::NetworkJoinMatch` |
| `0x8C5EA0` | `States::NetworkLeaveGameParty::Enter?` |
| `0x8C2D60` | `States::NetworkLeaveGameParty::NetworkLeaveGameParty` |
| `0x8C2DC0` | `States::NetworkOnLobbyStateChange::NetworkOnLobbyStateChange` |
| `0x8C8910` | `States::NetworkOnLobbyStateChange::Update` |
| `0x8C2E90` | `States::NetworkOnMatchRequesterMatchMakingStateChange::NetworkOnMatchRequesterMatchMakingStateChange` |
| `0x8C8A70` | `States::NetworkOnMatchRequesterMatchMakingStateChange::Update` |
| `0x8C2F60` | `States::NetworkOnMatchRequesterSessionStateChange::NetworkOnMatchRequesterSessionStateChange` |
| `0x8C8BD0` | `States::NetworkOnMatchRequesterSessionStateChange::Update` |
| `0x8D0120` | `States::NetworkPrepareToSwitchTrafficMode::Enter?` |
| `0x8CC4D0` | `States::NetworkPrepareToSwitchTrafficMode::NetworkPrepareToSwitchTrafficMode` |
| `0x8D0210` | `States::NetworkReadMatchmakingSessionType::Enter?` |
| `0x8CC530` | `States::NetworkReadMatchmakingSessionType::NetworkReadMatchmakingSessionType` |
| `0x8D0400` | `States::NetworkRequestCarMeetMatch::Enter?` |
| `0x8CC580` | `States::NetworkRequestCarMeetMatch::NetworkRequestCarMeetMatch` |
| `0x8D0670` | `States::NetworkRequestDirectIpMatch::Enter?` |
| `0x8D08D0` | `States::NetworkRequestFreeRoamMatch::Enter?` |
| `0x8CC610` | `States::NetworkRequestFreeRoamMatch::NetworkRequestFreeRoamMatch` |
| `0x8D0B60` | `States::NetworkRequestRoadTripMatch::Enter?` |
| `0x8CC6A0` | `States::NetworkRequestRoadTripMatch::NetworkRequestRoadTripMatch` |
| `0x8D0EA0` | `States::NetworkRoadTripApplyDestinationRewards::Enter?` |
| `0x8CC760` | `States::NetworkRoadTripGetEntryPoint::NetworkRoadTripGetEntryPoint` |
| `0x8D4140` | `States::NetworkRoadTripGetEntryPoint::Update` |
| `0x8D0F70` | `States::NetworkRoadTripHasLoadedCorrectEvent::Enter?` |
| `0x8CC800` | `States::NetworkRoadTripHasLoadedCorrectEvent::NetworkRoadTripHasLoadedCorrectEvent` |
| `0x8D4240` | `States::NetworkRoadTripHasLoadedCorrectEvent::Update` |
| `0x8CC890` | `States::NetworkRoadTripMustPlayerSelectNewCar::NetworkRoadTripMustPlayerSelectNewCar` |
| `0x8CC8E0` | `States::NetworkRoadTripOnServerStateChange::NetworkRoadTripOnServerStateChange` |
| `0x8D4310` | `States::NetworkRoadTripOnServerStateChange::Update` |
| `0x8D1300` | `States::NetworkRoadTripSelectDefaultCar::Enter?_x2` |
| `0x8D44C0` | `States::NetworkRoadTripSelectDefaultCar::Update_x2` |
| `0x8D10E0` | `States::NetworkRoadTripSetPlayerState::Enter?` |
| `0x8CC9A0` | `States::NetworkRoadTripSetPlayerState::NetworkRoadTripSetPlayerState` |
| `0x8D1160` | `States::NetworkRoadTripVoteForDestination::Enter?` |
| `0x8CCA00` | `States::NetworkRoadTripVoteForDestination::NetworkRoadTripVoteForDestination` |
| `0x8D11E0` | `States::NetworkRoadTripWaitForAtDestination::Enter?` |
| `0x8CCA60` | `States::NetworkRoadTripWaitForAtDestination::NetworkRoadTripWaitForAtDestination` |
| `0x8D4470` | `States::NetworkRoadTripWaitForAtDestination::Update` |
| `0x8CCAD0` | `States::NetworkSelectDefaultCar::NetworkSelectDefaultCar` |
| `0x8D15D0` | `States::NetworkSetActiveSessionEntityGroup::Enter?` |
| `0x8CCB40` | `States::NetworkSetActiveSessionEntityGroup::NetworkSetActiveSessionEntityGroup` |
| `0x8D16E0` | `States::NetworkSetFastTravelWithCurrentRaceStartLocation::Enter?` |
| `0x8D17F0` | `States::NetworkSetGamePartyGameSessionToTargetSession::Enter?` |
| `0x8D19F0` | `States::NetworkSetHasGrid::Enter?` |
| `0x8CCBB0` | `States::NetworkSetHasGrid::NetworkSetHasGrid` |
| `0x8D1A80` | `States::NetworkSetHasInitialCarBeenChosen::Enter?` |
| `0x8CCC10` | `States::NetworkSetHasInitialCarBeenChosen::NetworkSetHasInitialCarBeenChosen` |
| `0x8CCC70` | `States::NetworkSetHasLoadedCarsForAllParticipants::NetworkSetHasLoadedCarsForAllParticipants` |
| `0x8DCFB0` | `States::NetworkSetInitialCarLoading::Enter?` |
| `0x8D9080` | `States::NetworkSetInitialCarLoading::NetworkSetInitialCarLoading` |
| `0x8DD040` | `States::NetworkSetLocalUiCountdown::Enter?` |
| `0x8D90E0` | `States::NetworkSetLocalUiCountdown::NetworkSetLocalUiCountdown` |
| `0x8DD0D0` | `States::NetworkSetOverrideUniverse::Enter?` |
| `0x8D9170` | `States::NetworkSetOverrideUniverse::NetworkSetOverrideUniverse` |
| `0x8DD230` | `States::NetworkSetReady::Enter?` |
| `0x8D91E0` | `States::NetworkSetReady::NetworkSetReady` |
| `0x8DD700` | `States::NetworkSetRenderReady::Enter?` |
| `0x8D9240` | `States::NetworkSetRenderReady::NetworkSetRenderReady` |
| `0x8DD790` | `States::NetworkShouldAutoJoinCarMeet::Enter?` |
| `0x8D92A0` | `States::NetworkShouldAutoJoinCarMeet::NetworkShouldAutoJoinCarMeet` |
| `0x8E0280` | `States::NetworkShouldAutoJoinCarMeet::Update` |
| `0x8DD8F0` | `States::NetworkShouldAutoJoinMatchmakingSession::Enter?` |
| `0x8D9320` | `States::NetworkShouldAutoJoinMatchmakingSession::NetworkShouldAutoJoinMatchmakingSession` |
| `0x8DD9C0` | `States::NetworkShowSystemInviteToGameParty::Enter?` |
| `0x8D9370` | `States::NetworkShowSystemInviteToGameParty::NetworkShowSystemInviteToGameParty` |
| `0x8E0430` | `States::NetworkShowSystemInviteToGameParty::Update` |
| `0x8D93E0` | `States::NetworkSwitchOnDisconnectionType::NetworkSwitchOnDisconnectionType` |
| `0x8E0480` | `States::NetworkSwitchOnDisconnectionType::Update` |
| `0x8D9450` | `States::NetworkSwitchOnSessionType::NetworkSwitchOnSessionType` |
| `0x8E04F0` | `States::NetworkSwitchOnSessionType::Update` |
| `0x8DDA60` | `States::NetworkSwitchTrafficMode::Enter?` |
| `0x8D9520` | `States::NetworkSwitchTrafficMode::NetworkSwitchTrafficMode` |
| `0x8DDB60` | `States::NetworkValidateGamePartyGameSession::Enter?` |
| `0x8E05E0` | `States::NetworkWaitForAllPendingTraffic::Update` |
| `0x8E06B0` | `States::NetworkWaitForAllPlayerCarsLoaded::Update` |
| `0x8DDB80` | `States::NetworkWaitForAndShutDownGameChat::Enter?` |
| `0x8E0780` | `States::NetworkWaitForAndShutDownGameChat::Update` |
| `0x8D9580` | `States::NetworkWaitForCarLoadingCutscene::NetworkWaitForCarLoadingCutscene` |
| `0x8E0820` | `States::NetworkWaitForCarLoadingCutscene::Update` |
| `0x8E0990` | `States::NetworkWaitForCarsLoaded::Update` |
| `0x8DDBD0` | `States::NetworkWaitForCountdown::Enter?` |
| `0x8D95D0` | `States::NetworkWaitForCountdown::NetworkWaitForCountdown` |
| `0x8E0B90` | `States::NetworkWaitForCountdown::Update` |
| `0x8E0D30` | `States::NetworkWaitForDeactiveSessionEntityGroup::Update` |
| `0x8E0E00` | `States::NetworkWaitForDisconnectionComplete::Update` |
| `0x8E0E40` | `States::NetworkWaitForInitialCarLoadingComplete::Update` |
| `0x8E0FF0` | `States::NetworkWaitForLocalConsoleSessionEntryFinalised::Update` |
| `0x8D9700` | `States::NetworkWaitForMatchmakingSessionInitialised::NetworkWaitForMatchmakingSessionInitialised` |
| `0x8E1060` | `States::NetworkWaitForMatchmakingSessionInitialised::Update` |
| `0x8D9750` | `States::NetworkWaitForParticipatingInRace::NetworkWaitForParticipatingInRace` |
| `0x8E1180` | `States::NetworkWaitForParticipatingInRace::Update` |
| `0x8EEA40` | `States::NetworkWaitForPartyViewRefresh::Update` |
| `0x8EEB20` | `States::NetworkWaitForRaceEnd::Update` |
| `0x8E5570` | `States::NetworkWaitForSynchronisation::NetworkWaitForSynchronisation` |
| `0x8EEB90` | `States::NetworkWaitForSynchronisation::Update` |
| `0x8E96A0` | `States::OnParentTransition::Enter?_x3` |
| `0x8E5600` | `States::OnParentTransition::OnParentTransition` |
| `0x8EEC90` | `States::OnParentTransition::Update` |
| `0x8E96D0` | `States::OverrideTrackSwapSpawnPosition::Enter?` |
| `0x8E5670` | `States::OverrideTrackSwapSpawnPosition::OverrideTrackSwapSpawnPosition` |
| `0x8E97A0` | `States::OverrideUiRacificationMode::Enter?` |
| `0x8E56E0` | `States::OverrideUiRacificationMode::OverrideUiRacificationMode` |
| `0x8EED20` | `States::OverrideUiRacificationMode::Update` |
| `0x976980` | `States::PauseCutscene::Enter?` |
| `0x8E98E0` | `States::PauseGame::Enter?` |
| `0x8E57A0` | `States::PauseGame::PauseGame` |
| `0x8E9970` | `States::PausePhysics::Enter?` |
| `0x8E5830` | `States::PausePhysics::PausePhysics` |
| `0x8FC310` | `States::PauseRadio::Enter?_x2` |
| `0x8F5480` | `States::PauseRadio::PauseRadio` |
| `0x8E9A70` | `States::PauseWeather::Enter?` |
| `0x8E5890` | `States::PauseWeather::PauseWeather` |
| `0x8E9C00` | `States::PlaceCarAtPosBase::Enter?_x3` |
| `0x8E5920` | `States::PlaceCarAtPosBase::PlaceCarAtPosBase` |
| `0x8EA230` | `States::PlaceCarAtRaceActivation::Enter?` |
| `0x8EA5A0` | `States::PlaceCarAtRestorePoint::Enter?` |
| `0x8E5A00` | `States::PlaceCarAtRestorePoint::PlaceCarAtRestorePoint` |
| `0x8EA730` | `States::PlaceCarsOnGrid::Enter?` |
| `0x8EA8A0` | `States::PlacePlayerCarAtHubExit::Enter?` |
| `0x8E5AC0` | `States::PlacePlayerCarAtHubExit::PlacePlayerCarAtHubExit` |
| `0x8EAC00` | `States::PlacePlayerCarAtRouteLocator::Enter?` |
| `0x8E5B20` | `States::PlacePlayerCarAtRouteLocator::PlacePlayerCarAtRouteLocator` |
| `0x8EB190` | `States::PlaceUICar::Enter?` |
| `0x8E5C50` | `States::PlaceUICar::PlaceUICar` |
| `0x96C580` | `States::PlayContinueRoadTripVO::Enter?` |
| `0x96C780` | `States::PlayCurrentHubVO::Enter?` |
| `0x976A00` | `States::PlayCutscene::Enter?` |
| `0x8EB370` | `States::PlayerCarControl::Enter?` |
| `0x8E5D30` | `States::PlayerCarControl::PlayerCarControl` |
| `0x8E5D90` | `States::PlayerHasCarReward::PlayerHasCarReward` |
| `0x8EED40` | `States::PlayerHasCarReward::Update` |
| `0x8E5DE0` | `States::PlayerHasCreditReward::PlayerHasCreditReward` |
| `0x8EED80` | `States::PlayerHasCreditReward::Update` |
| `0x8EB430` | `States::PlaygroundGamesVO::Enter?` |
| `0x8E5E30` | `States::PlaygroundGamesVO::PlaygroundGamesVO` |
| `0x8EB2D0` | `States::PlayUISoundEvent::Enter?` |
| `0x8E5CC0` | `States::PlayUISoundEvent::PlayUISoundEvent` |
| `0x8EB4D0` | `States::PostRaceCreditsRewardData::Enter?` |
| `0x8E5EA0` | `States::PostRaceCreditsRewardData::PostRaceCreditsRewardData` |
| `0x976A80` | `States::PostRacePhotosensitivityHack::Enter?` |
| `0x9736B0` | `States::PostRacePhotosensitivityHack::PostRacePhotosensitivityHack` |
| `0x978A40` | `States::PostRacePhotosensitivityHack::Update` |
| `0x8EB5A0` | `States::PrepareCarMeetCarForCutscene::Enter?` |
| `0x8EBB60` | `States::PrepareForOpenWorldMode::Enter` |
| `0x8FC390` | `States::PrepareForRaceMode::Enter?` |
| `0x8FC3C0` | `States::PrivilegeStatusEquals::Enter?` |
| `0x8F54E0` | `States::PrivilegeStatusEquals::PrivilegeStatusEquals` |
| `0x8FC530` | `States::ProcessDeferredChampionship::Enter?` |
| `0x8F55A0` | `States::ProcessDeferredChampionship::ProcessDeferredChampionship` |
| `0x8F5620` | `States::RaceHasTraffic::RaceHasTraffic` |
| `0x902680` | `States::RaceHasTraffic::Update` |
| `0x8F5670` | `States::RaceIsPlaygroundEvent::RaceIsPlaygroundEvent` |
| `0x8FC5F0` | `States::RadioChangeStation::Enter?` |
| `0x8F56C0` | `States::RadioChangeStation::RadioChangeStation` |
| `0x8FC6A0` | `States::RadioClearTemporaryUnlockedStations::Enter?` |
| `0x8FC710` | `States::RadioEnableDJ::Enter?` |
| `0x8F5730` | `States::RadioEnableDJ::RadioEnableDJ` |
| `0x8FC7D0` | `States::RadioEnableStingers::Enter?` |
| `0x8F5790` | `States::RadioEnableStingers::RadioEnableStingers` |
| `0x8FC850` | `States::RadioIsStationUnlocked::Enter?` |
| `0x8F57F0` | `States::RadioIsStationUnlocked::RadioIsStationUnlocked` |
| `0x8FC920` | `States::RadioLockPlayState::Enter?` |
| `0x8F5890` | `States::RadioLockPlayState::RadioLockPlayState` |
| `0x8F5940` | `States::RadioPauseWrapper::RadioPauseWrapper` |
| `0x8FCA00` | `States::RadioResetTrackPlaylists::Enter?` |
| `0x8F59A0` | `States::RadioResetTrackPlaylists::RadioResetTrackPlaylists` |
| `0x8FCAE0` | `States::RadioSetMusicFromGameOptions::Enter?` |
| `0x8F5A20` | `States::RadioSetMusicFromGameOptions::RadioSetMusicFromGameOptions` |
| `0x8FCC90` | `States::RadioSetMusicTrack::Enter?` |
| `0x8F5AF0` | `States::RadioSetMusicTrack::RadioSetMusicTrack` |
| `0x8FD000` | `States::RadioSetPlayState::Enter?` |
| `0x8F5D90` | `States::RadioSetPlayState::RadioSetPlayState` |
| `0x8FD0B0` | `States::RadioSetStation::Enter?` |
| `0x8F5DF0` | `States::RadioSetStation::RadioSetStation` |
| `0x8FD160` | `States::RadioSetStationUnlocked::Enter?` |
| `0x8F5E60` | `States::RadioSetStationUnlocked::RadioSetStationUnlocked` |
| `0x8FD260` | `States::RadioSetStingerPlaylist::Enter?` |
| `0x8F5F00` | `States::RadioSetStingerPlaylist::RadioSetStingerPlaylist` |
| `0x8FD2E0` | `States::RadioSetTrackOffset::Enter?` |
| `0x8F5F70` | `States::RadioSetTrackOffset::RadioSetTrackOffset` |
| `0x8FD3B0` | `States::RadioSetTrackPlaylist::Enter?` |
| `0x8F6000` | `States::RadioSetTrackPlaylist::RadioSetTrackPlaylist` |
| `0x8FD430` | `States::RadioStationPopStack::Enter?` |
| `0x8FD4A0` | `States::RadioStationPushStack::Enter?` |
| `0x8FD510` | `States::Reboot::Enter?` |
| `0x8F6070` | `States::Reboot::Reboot` |
| `0x8FD580` | `States::RefreshTokenCount::Enter?` |
| `0x8FD5A0` | `States::ReinitializeTrafficModels::Enter?` |
| `0x8FD690` | `States::ReleaseGameControl::Enter?` |
| `0x8F60D0` | `States::ReleaseGameControl::ReleaseGameControl` |
| `0x8FD6E0` | `States::RemoveAIPlayers::Enter?` |
| `0x8FD700` | `States::RemoveFreeCar::Enter?` |
| `0x8F6130` | `States::RemoveFreeCar::RemoveFreeCar` |
| `0x8FD810` | `States::ResetCameraToPlayer::Enter?` |
| `0x8F61A0` | `States::ResetCameraToPlayer::ResetCameraToPlayer` |
| `0x8FD920` | `States::ResetCarDamage::Enter?` |
| `0x8F6200` | `States::ResetCarDamage::ResetCarDamage` |
| `0x8FDB80` | `States::ResetE3Options::Enter?` |
| `0x8FDCD0` | `States::ResetGameForRace::Enter?` |
| `0x8FDD00` | `States::ResetPlayerCarInPlace::Enter?` |
| `0x8F6290` | `States::ResetPlayerCarInPlace::ResetPlayerCarInPlace` |
| `0x96CA00` | `States::ResetToInitial::Enter?` |
| `0x8FDE80` | `States::ResetVelocityForAllCars::Enter?` |
| `0x976AC0` | `States::ResolveCutscene::Enter?` |
| `0x8FDFF0` | `States::RestoreCarPosition::Enter?` |
| `0x976B40` | `States::ResumeCutscene::Enter?` |
| `0x979120` | `States::ResumeHandOfGodDetection::Enter?` |
| `0x8F6340` | `States::RoadTripEventHasRoute::RoadTripEventHasRoute` |
| `0x9026C0` | `States::RoadTripEventHasRoute::Update` |
| `0x8F6390` | `States::RoadTripEventUsesWaypointZero::RoadTripEventUsesWaypointZero` |
| `0x902720` | `States::RoadTripEventUsesWaypointZero::Update` |
| `0x90F9F0` | `States::RoadTripRewardsCutsceneController::Enter?` |
| `0x908950` | `States::RoadTripRewardsCutsceneController::RoadTripRewardsCutsceneController` |
| `0x90FFE0` | `States::RoadTripVO::Enter?` |
| `0x908A50` | `States::RoadTripVO::RoadTripVO` |
| `0x9100D0` | `States::RouteAssignment::Enter?` |
| `0x908AC0` | `States::RouteAssignment::RouteAssignment` |
| `0x9685A0` | `States::RunANNARecommendations::RunANNARecommendations` |
| `0x96F7B0` | `States::RunANNARecommendations::Update` |
| `0x9104A0` | `States::SatNavHasValidRoute::Enter?` |
| `0x908B50` | `States::SatNavHasValidRoute::SatNavHasValidRoute` |
| `0x910590` | `States::SaveProfile::Enter?` |
| `0x908BB0` | `States::SaveProfile::SaveProfile` |
| `0x910630` | `States::ScoreboardManagerUpdatePostRace::Enter?` |
| `0x917CA0` | `States::ScoreboardManagerUpdatePostRace::Update` |
| `0x917CC0` | `States::ScoreboardManagerWaitForPostRace::Update` |
| `0x910660` | `States::SelectCarInWorld::Enter?` |
| `0x910DC0` | `States::SelectRecommendedUICar::Enter?` |
| `0x908C10` | `States::SelectRecommendedUICar::SelectRecommendedUICar` |
| `0x910FE0` | `States::SelectRecommendedUICarIE::Enter?` |
| `0x9110C0` | `States::SendEvent::Enter?_x2` |
| `0x908CB0` | `States::SendEvent::SendEvent` |
| `0x908DE0` | `States::SendEventWrapper::SendEventWrapper` |
| `0x9112E0` | `States::SetCarAIDriving::Enter?` |
| `0x908E60` | `States::SetCarAIDriving::SetCarAIDriving` |
| `0x9113F0` | `States::SetCarAIFreeRoamRoute::Enter?` |
| `0x908EF0` | `States::SetCarAIFreeRoamRoute::SetCarAIFreeRoamRoute` |
| `0x9116A0` | `States::SetCarCampaign::Enter?` |
| `0x908F80` | `States::SetCarCampaign::SetCarCampaign` |
| `0x9119A0` | `States::SetCarMeetSlotCarEntranceCutscenesPaused::Enter?` |
| `0x909010` | `States::SetCarMeetSlotCarEntranceCutscenesPaused::SetCarMeetSlotCarEntranceCutscenesPaused` |
| `0x911BE0` | `States::SetCarMeetSlotState::Enter?` |
| `0x909070` | `States::SetCarMeetSlotState::SetCarMeetSlotState` |
| `0x911E20` | `States::SetCarRoute::Enter?` |
| `0x9090E0` | `States::SetCarRoute::SetCarRoute` |
| `0x9126F0` | `States::SetChildBucketStickyFromCurrentRace::Enter?` |
| `0x912740` | `States::SetCurrentCareerRace::Enter?` |
| `0x909220` | `States::SetCurrentCareerRace::SetCurrentCareerRace` |
| `0x912860` | `States::SetCurrentPlayerEventContext::Enter?` |
| `0x909280` | `States::SetCurrentPlayerEventContext::SetCurrentPlayerEventContext` |
| `0x976BC0` | `States::SetCutsceneLooping::Enter?` |
| `0x973710` | `States::SetCutsceneLooping::SetCutsceneLooping` |
| `0x912930` | `States::SetDestinationHubLocation::Enter?` |
| `0x9092F0` | `States::SetDestinationHubLocation::SetDestinationHubLocation` |
| `0x912A00` | `States::SetDialogueContextState::Enter?` |
| `0x909360` | `States::SetDialogueContextState::SetDialogueContextState` |
| `0x912B00` | `States::SetDialogueContextStateWrapper::Enter?` |
| `0x9093D0` | `States::SetDialogueContextStateWrapper::SetDialogueContextStateWrapper` |
| `0x912C30` | `States::SetDriverVisible::Enter?` |
| `0x909460` | `States::SetDriverVisible::SetDriverVisible` |
| `0x920B70` | `States::SetDriverVisibleInUICar::Enter?` |
| `0x91C620` | `States::SetDriverVisibleInUICar::SetDriverVisibleInUICar` |
| `0x89B330` | `States::SetFeatureIntroducedForIE::Enter?` |
| `0x894FB0` | `States::SetFeatureIntroducedForIE::SetFeatureIntroducedForIE` |
| `0x8A4810` | `States::SetFeatureIntroducedForIslandIE::Enter?` |
| `0x8A16D0` | `States::SetFeatureIntroducedForIslandIE::SetFeatureIntroducedForIslandIE` |
| `0x89B3A0` | `States::SetFirstCarMeetComplete::Enter?` |
| `0x89B3C0` | `States::SetFirstShowcaseComplete::Enter?` |
| `0x920C70` | `States::SetFocusCarInAutovistaWrapper::Enter?` |
| `0x91C680` | `States::SetFocusCarInAutovistaWrapper::SetFocusCarInAutovistaWrapper` |
| `0x920FC0` | `States::SetForcedCamera::Enter?` |
| `0x91C6E0` | `States::SetForcedCamera::SetForcedCamera` |
| `0x9210B0` | `States::SetFreeLookYawLimit::Enter?` |
| `0x91C750` | `States::SetFreeLookYawLimit::SetFreeLookYawLimit` |
| `0x921150` | `States::SetGetInPurchasedCar::Enter?` |
| `0x91C7C0` | `States::SetGetInPurchasedCar::SetGetInPurchasedCar` |
| `0x9211C0` | `States::SetHudSuspended::Enter?` |
| `0x91C820` | `States::SetHudSuspended::SetHudSuspended` |
| `0x921350` | `States::SetInviteCountdown::Enter?` |
| `0x91C8B0` | `States::SetInviteCountdown::SetInviteCountdown` |
| `0x921480` | `States::SetIslandCarCampaign::Enter?` |
| `0x91C940` | `States::SetIslandCarCampaign::SetIslandCarCampaign` |
| `0x924E00` | `States::SetIslandCarCampaign::Update` |
| `0x921790` | `States::SetMapVO::Enter?` |
| `0x91C9D0` | `States::SetMapVO::SetMapVO` |
| `0x921830` | `States::SetNextRoadTripLocationFromProgress::Enter?` |
| `0x9218D0` | `States::SetObservedInstallStage::Enter?` |
| `0x91CA40` | `States::SetObservedInstallStage::SetObservedInstallStage` |
| `0x921950` | `States::SetParkingBrake::Enter?` |
| `0x91CAC0` | `States::SetParkingBrake::SetParkingBrake` |
| `0x89B3E0` | `States::SetPlaceholderLabel::Enter?` |
| `0x895020` | `States::SetPlaceholderLabel::SetPlaceholderLabel` |
| `0x921A60` | `States::SetPlayerCarChoice::Enter?` |
| `0x91CB50` | `States::SetPlayerCarChoice::SetPlayerCarChoice` |
| `0x921B40` | `States::SetPlayerLobbyState::Enter?` |
| `0x91CBE0` | `States::SetPlayerLobbyState::SetPlayerLobbyState` |
| `0x921C90` | `States::SetPlayerStat::Enter?` |
| `0x91CC40` | `States::SetPlayerStat::SetPlayerStat` |
| `0x921E80` | `States::SetPlayerStatsEnabled::Enter?` |
| `0x91CD10` | `States::SetPlayerStatsEnabled::SetPlayerStatsEnabled` |
| `0x8FE2D0` | `States::SetPlayFromDJ::Enter?` |
| `0x921FB0` | `States::SetPostRaceRewardsStage::Enter?` |
| `0x91CDB0` | `States::SetPostRaceRewardsStage::SetPostRaceRewardsStage` |
| `0x922060` | `States::SetRaceConnectivity::Enter?` |
| `0x91CE20` | `States::SetRaceConnectivity::SetRaceConnectivity` |
| `0x922120` | `States::SetRaceLineMode::Enter?` |
| `0x91CE90` | `States::SetRaceLineMode::SetRaceLineMode` |
| `0x922250` | `States::SetRacingLineVisibility::Enter?` |
| `0x91CF20` | `States::SetRacingLineVisibility::SetRacingLineVisibility` |
| `0x922350` | `States::SetRemotePrediction::Enter?` |
| `0x91CF80` | `States::SetRemotePrediction::SetRemotePrediction` |
| `0x9225C0` | `States::SetRichPresence::Enter?` |
| `0x91CFE0` | `States::SetRichPresence::SetRichPresence` |
| `0x922770` | `States::SetRoadSpeeds::Enter?` |
| `0x91D080` | `States::SetRoadSpeeds::SetRoadSpeeds` |
| `0x922900` | `States::SetRoadTripLocation::Enter?` |
| `0x91D0F0` | `States::SetRoadTripLocation::SetRoadTripLocation` |
| `0x92E840` | `States::SetRoutePresentation::Enter?` |
| `0x929620` | `States::SetRoutePresentation::SetRoutePresentation` |
| `0x92E920` | `States::SetSatNavRouteAsEventRoute::Enter?` |
| `0x9296B0` | `States::SetSatNavRouteAsEventRoute::SetSatNavRouteAsEventRoute` |
| `0x89B480` | `States::SetSecondShowcaseComplete::Enter?` |
| `0x92EA80` | `States::SetSimulationRender::Enter?` |
| `0x929710` | `States::SetSimulationRender::SetSimulationRender` |
| `0x9297A0` | `States::SetSpawnMode::SetSpawnMode` |
| `0x92EE40` | `States::SetStateParameterFromComponentProperty::Enter?` |
| `0x929830` | `States::SetStateParameterFromComponentProperty::SetStateParameterFromComponentProperty` |
| `0x92EFC0` | `States::SetSystemSpeechEventState::Enter?` |
| `0x929960` | `States::SetSystemSpeechEventState::SetSystemSpeechEventState` |
| `0x92F040` | `States::SetTimeOfDay::Enter?` |
| `0x9299D0` | `States::SetTimeOfDay::SetTimeOfDay` |
| `0x92F310` | `States::SetTimeOfDayFromGameOptions::Enter?` |
| `0x929B10` | `States::SetTimeOfDayFromGameOptions::SetTimeOfDayFromGameOptions` |
| `0x8BC3C0` | `States::SetUICarFromPlayerCar::Enter?` |
| `0x92F430` | `States::SetUICarHeadlightsState::Enter?` |
| `0x929B90` | `States::SetUICarHeadlightsState::SetUICarHeadlightsState` |
| `0x92F500` | `States::SetUICarHidden::Enter?` |
| `0x929C00` | `States::SetUICarHidden::SetUICarHidden` |
| `0x92F650` | `States::SetUIContext::Enter?` |
| `0x929C60` | `States::SetUIContext::SetUIContext` |
| `0x92FBC0` | `States::SetupFreeRoamGame::Enter?` |
| `0x929EB0` | `States::SetupFreeRoamGame::SetupFreeRoamGame` |
| `0x92FD40` | `States::SetupGamePlayers::Enter?` |
| `0x92FD60` | `States::SetupGameplayLogManager::Enter?` |
| `0x92FD80` | `States::SetupHardcoreMode::Enter?` |
| `0x929F10` | `States::SetupHardcoreMode::SetupHardcoreMode` |
| `0x92FEE0` | `States::SetupMapAnimation::Enter?` |
| `0x929F90` | `States::SetupMapAnimation::SetupMapAnimation` |
| `0x89B4A0` | `States::SetupNextBlockingEventMapReveal::Enter?` |
| `0x8950A0` | `States::SetupNextBlockingEventMapReveal::SetupNextBlockingEventMapReveal` |
| `0x9307C0` | `States::SetupScoreboardManager::Enter?` |
| `0x930540` | `States::SetupScoreManager::Enter?` |
| `0x9307E0` | `States::SetupVideo::Enter?` |
| `0x92A040` | `States::SetupVideo::SetupVideo` |
| `0x88DA40` | `States::SetWaitForFocusCar::Enter?` |
| `0x889620` | `States::SetWaitForFocusCar::SetWaitForFocusCar` |
| `0x92F750` | `States::SetWeatherControl::Enter?` |
| `0x929D00` | `States::SetWeatherControl::SetWeatherControl` |
| `0x92F9B0` | `States::SetWeatherFromGameOptions::Enter?` |
| `0x929E50` | `States::SetWeatherFromGameOptions::SetWeatherFromGameOptions` |
| `0x930A60` | `States::ShouldCarMeetSlotExitForNetworkCarChangeRequest::Enter?` |
| `0x92A150` | `States::ShouldCarMeetSlotExitForNetworkCarChangeRequest::ShouldCarMeetSlotExitForNetworkCarChangeRequest` |
| `0x930B90` | `States::ShouldCarMeetSlotExitForPendingSlot::Enter?` |
| `0x92A1A0` | `States::ShouldCarMeetSlotExitForPendingSlot::ShouldCarMeetSlotExitForPendingSlot` |
| `0x93BD80` | `States::ShouldLoadBackToRaceStart::Enter?` |
| `0x938710` | `States::ShouldLoadBackToRaceStart::ShouldLoadBackToRaceStart` |
| `0x93BDE0` | `States::ShouldShowIslandIEMapAnimation::Enter?` |
| `0x938760` | `States::ShouldShowIslandIEMapAnimation::ShouldShowIslandIEMapAnimation` |
| `0x93BF10` | `States::ShouldShowMapPostRace::Enter?` |
| `0x9387B0` | `States::ShouldShowMapPostRace::ShouldShowMapPostRace` |
| `0x93BF50` | `States::ShouldUpdateSimulationWhenPaused::Enter?` |
| `0x938800` | `States::ShouldUpdateSimulationWhenPaused::ShouldUpdateSimulationWhenPaused` |
| `0x96CBD0` | `States::ShowAndWaitForCommand::Enter?` |
| `0x968670` | `States::ShowAndWaitForCommand::ShowAndWaitForCommand` |
| `0x96F9E0` | `States::ShowAndWaitForCommand::Update` |
| `0x93BFD0` | `States::ShowBucketListRivals::Enter?` |
| `0x938860` | `States::ShowBucketListRivals::ShowBucketListRivals` |
| `0x96CDF0` | `States::ShowCommand::Enter?` |
| `0x968720` | `States::ShowCommand::ShowCommand` |
| `0x93C2B0` | `States::ShowGameWorld::Enter?` |
| `0x93C2D0` | `States::ShowHomespace::Enter?` |
| `0x93C2F0` | `States::ShowHudInstruction::Enter?` |
| `0x938920` | `States::ShowHudInstruction::ShowHudInstruction` |
| `0x257330` | `States::ShowUIScreen::Enter?_x204` |
| `0x242200` | `States::ShowUIScreen::ShowUIScreen` |
| `0x9389E0` | `States::ShowWristbandLevelUp::ShowWristbandLevelUp` |
| `0x93F000` | `States::ShowWristbandLevelUp::Update` |
| `0x93C500` | `States::SnapCarsToRoad::Enter?` |
| `0x938A30` | `States::SnapCarsToRoad::SnapCarsToRoad` |
| `0x93C660` | `States::StartDriving::Enter?` |
| `0x93C6F0` | `States::StartRace::Enter?` |
| `0x93C7A0` | `States::StartRaceCounter::Enter?` |
| `0x938A90` | `States::StateFlowTimer::StateFlowTimer` |
| `0x93C7D0` | `States::StopCar::Enter?` |
| `0x938B90` | `States::StopCar::StopCar` |
| `0x976C80` | `States::StopCutscene::Enter?` |
| `0x938C70` | `States::StopTimeOfDay::StopTimeOfDay` |
| `0x93CA40` | `States::StoreCarPosition::Enter?` |
| `0x938CD0` | `States::StoreCarPosition::StoreCarPosition` |
| `0x93CE90` | `States::StoreCompletedEvent::Enter?` |
| `0x93CFD0` | `States::SwapTrack::Enter?` |
| `0x938E30` | `States::SwapTrack::SwapTrack` |
| `0x93F070` | `States::SwapTrack::Update` |
| `0x93D090` | `States::SwitchDynamicRenderMode::Enter?` |
| `0x938EA0` | `States::SwitchDynamicRenderMode::SwitchDynamicRenderMode` |
| `0x938F10` | `States::SwitchOnActiveTrack::SwitchOnActiveTrack` |
| `0x93F0F0` | `States::SwitchOnActiveTrack::Update` |
| `0x938FA0` | `States::SwitchOnCareerEventType::SwitchOnCareerEventType` |
| `0x93F1C0` | `States::SwitchOnCareerEventType::Update` |
| `0x93D150` | `States::SwitchOnCareerLocation::Enter?` |
| `0x939040` | `States::SwitchOnCareerLocation::SwitchOnCareerLocation` |
| `0x942280` | `States::SwitchOnCareerRaceMode::SwitchOnCareerRaceMode` |
| `0x949C60` | `States::SwitchOnCareerRaceMode::Update` |
| `0x945B40` | `States::SwitchOnCarMeetSlotState::Enter?` |
| `0x942180` | `States::SwitchOnCarMeetSlotState::SwitchOnCarMeetSlotState` |
| `0x945C90` | `States::SwitchToChosenCamera::Enter?` |
| `0x945D70` | `States::SwitchToCorrectTrackEndRace::Enter?` |
| `0x9423D0` | `States::SwitchToCorrectTrackEndRace::SwitchToCorrectTrackEndRace` |
| `0x945E50` | `States::SwitchToCorrectTrackStartRace::Enter?` |
| `0x942440` | `States::SwitchToCorrectTrackStartRace::SwitchToCorrectTrackStartRace` |
| `0x949E40` | `States::SwitchToCorrectTrackStartRace::Update` |
| `0x930CC0` | `States::SystemSpeechEventWrapper::Enter?` |
| `0x92A1F0` | `States::SystemSpeechEventWrapper::SystemSpeechEventWrapper` |
| `0x946060` | `States::TimeOfDayHasTargetTime::Enter?` |
| `0x942530` | `States::TimeOfDayHasTargetTime::TimeOfDayHasTargetTime` |
| `0x976D50` | `States::TogglePauseCutscene::Enter?` |
| `0x96CFC0` | `States::TriggerANNATutorial::Enter?` |
| `0x968790` | `States::TriggerANNATutorial::TriggerANNATutorial` |
| `0x9460B0` | `States::TriggerDJLine::Enter?` |
| `0x942580` | `States::TriggerDJLine::TriggerDJLine` |
| `0x946210` | `States::TriggerIECarSelectVO::Enter?` |
| `0x942620` | `States::TriggerIECarSelectVO::TriggerIECarSelectVO` |
| `0x949F30` | `States::TriggerIECarSelectVO::Update` |
| `0x946390` | `States::TriggerVO::Enter?` |
| `0x942690` | `States::TriggerVO::TriggerVO` |
| `0x949FA0` | `States::TriggerVO::Update` |
| `0x9466E0` | `States::TryHorizonRecommendsQuery::Enter?` |
| `0x942830` | `States::TryHorizonRecommendsQuery::TryHorizonRecommendsQuery` |
| `0x94A070` | `States::TryHorizonRecommendsQuery::Update` |
| `0x9467D0` | `States::UIContextWrapper::Enter?` |
| `0x9428B0` | `States::UIContextWrapper::UIContextWrapper` |
| `0x976DD0` | `States::UnloadCutscene::Enter?` |
| `0x942920` | `States::UnloadEntityOnExit::UnloadEntityOnExit` |
| `0x946890` | `States::UnloadFestivalCars::Enter?` |
| `0x942990` | `States::UnloadFestivalCars::UnloadFestivalCars` |
| `0x946A00` | `States::UnloadHomespace::Enter?` |
| `0x946A30` | `States::UnloadNavigationWorld::Enter?` |
| `0x946AF0` | `States::UnloadPlayerCar::Enter?` |
| `0x946D30` | `States::UnloadTrafficCars::Enter?` |
| `0x946E20` | `States::UnloadTriggerZone::Enter?` |
| `0x9429F0` | `States::UnloadTriggerZone::UnloadTriggerZone` |
| `0x946F90` | `States::UnloadUICar::Enter` |
| `0x942A60` | `States::UnloadUICar::UnloadUICar` |
| `0x942B20` | `States::UnlockedNewWristband::UnlockedNewWristband` |
| `0x94A100` | `States::UnlockedNewWristband::Update` |
| `0x947280` | `States::UnlockHeats::Enter?` |
| `0x942AC0` | `States::UnlockHeats::UnlockHeats` |
| `0x8BC460` | `States::UnsetUICarFromPlayerCar::Enter?` |
| `0x947310` | `States::UpdateCachedEventInfo::Enter?` |
| `0x947380` | `States::UpdateChampionshipStandingsForPostRace::Enter?` |
| `0x956800` | `States::UpdateIEProgress::Update` |
| `0x94DAF0` | `States::UpdateIEProgress::UpdateIEProgress` |
| `0x952410` | `States::UpdateIslandProgress::Enter?` |
| `0x94DB40` | `States::UpdateIslandProgress::UpdateIslandProgress` |
| `0x952640` | `States::UpdatePlayerCarStats::Enter?` |
| `0x9526C0` | `States::UpdatePlayerDriversWristband::Enter?` |
| `0x952740` | `States::UpdatePlayerMiscStats::Enter?` |
| `0x952840` | `States::UpdateRoadTripProgress::Enter?` |
| `0x94DBC0` | `States::UpdateRoadTripProgress::UpdateRoadTripProgress` |
| `0x952A80` | `States::UpgradeAICars::Enter?` |
| `0x94DC40` | `States::UpgradeAICars::UpgradeAICars` |
| `0x956B00` | `States::WaitForAITraining::Update` |
| `0x952E20` | `States::WaitForBeatRival::Enter?` |
| `0x956B40` | `States::WaitForBeatRival::Update` |
| `0x94DCA0` | `States::WaitForBeatRival::WaitForBeatRival` |
| `0x952EB0` | `States::WaitForBucketListAllPlayersReady::Enter?` |
| `0x956DC0` | `States::WaitForBucketListAllPlayersReady::Update` |
| `0x94DD50` | `States::WaitForBucketListAllPlayersReady::WaitForBucketListAllPlayersReady` |
| `0x953000` | `States::WaitForBucketListPartner::Enter?` |
| `0x956ED0` | `States::WaitForBucketListPartner::Update` |
| `0x94DE20` | `States::WaitForBucketListPartner::WaitForBucketListPartner` |
| `0x9530F0` | `States::WaitForBucketListResult::Enter?` |
| `0x957000` | `States::WaitForBucketListResult::Update` |
| `0x94DF00` | `States::WaitForBucketListResult::WaitForBucketListResult` |
| `0x953210` | `States::WaitForBucketListSlotReady::Enter?` |
| `0x957020` | `States::WaitForBucketListSlotReady::Update` |
| `0x94DFD0` | `States::WaitForBucketListSlotReady::WaitForBucketListSlotReady` |
| `0x957090` | `States::WaitForButtonPress::Update` |
| `0x94E060` | `States::WaitForButtonPress::WaitForButtonPress` |
| `0x957170` | `States::WaitForButtonPressUnsafe::Update` |
| `0x94E120` | `States::WaitForButtonPressUnsafe::WaitForButtonPressUnsafe` |
| `0x953310` | `States::WaitForCarMeetAutoShowDisabled::Enter?` |
| `0x9572F0` | `States::WaitForCarMeetAutoShowDisabled::Update` |
| `0x94E1E0` | `States::WaitForCarMeetAutoShowDisabled::WaitForCarMeetAutoShowDisabled` |
| `0x9533F0` | `States::WaitForCarMeetEmpty::Enter?` |
| `0x957360` | `States::WaitForCarMeetEmpty::Update` |
| `0x94E250` | `States::WaitForCarMeetEmpty::WaitForCarMeetEmpty` |
| `0x9534D0` | `States::WaitForCarMeetRoadEmpty::Enter?` |
| `0x9575A0` | `States::WaitForCarMeetRoadEmpty::Update` |
| `0x94E2C0` | `States::WaitForCarMeetRoadEmpty::WaitForCarMeetRoadEmpty` |
| `0x9535F0` | `States::WaitForCarMeetSlotAnimationReady::Enter?` |
| `0x9577A0` | `States::WaitForCarMeetSlotAnimationReady::Update` |
| `0x94E360` | `States::WaitForCarMeetSlotAnimationReady::WaitForCarMeetSlotAnimationReady` |
| `0x953B60` | `States::WaitForCarMeetSlotAnimationTrigger::Enter?` |
| `0x9578A0` | `States::WaitForCarMeetSlotAnimationTrigger::Update` |
| `0x94E440` | `States::WaitForCarMeetSlotAnimationTrigger::WaitForCarMeetSlotAnimationTrigger` |
| `0x954210` | `States::WaitForCarMeetSlotCarLoad::Enter?` |
| `0x957A50` | `States::WaitForCarMeetSlotCarLoad::Update` |
| `0x94E560` | `States::WaitForCarMeetSlotCarLoad::WaitForCarMeetSlotCarLoad` |
| `0x957F10` | `States::WaitForCarMeetSlotLODStateReady::Update` |
| `0x94E630` | `States::WaitForCarMeetSlotLODStateReady::WaitForCarMeetSlotLODStateReady` |
| `0x958150` | `States::WaitForCarMeetSlotRestart::Update` |
| `0x958240` | `States::WaitForCarMeetSlotState::Update` |
| `0x94E6D0` | `States::WaitForCarMeetSlotState::WaitForCarMeetSlotState` |
| `0x9605C0` | `States::WaitForCarMeetSlotUnSelected::Enter?` |
| `0x963BC0` | `States::WaitForCarMeetSlotUnSelected::Update` |
| `0x95C410` | `States::WaitForCarMeetSlotUnSelected::WaitForCarMeetSlotUnSelected` |
| `0x96FB80` | `States::WaitForCommand::Update` |
| `0x9687E0` | `States::WaitForCommand::WaitForCommand` |
| `0x978BC0` | `States::WaitForCutscene::Update` |
| `0x973780` | `States::WaitForCutscene::WaitForCutscene` |
| `0x978D10` | `States::WaitForCutsceneCinematicReady::Update` |
| `0x978DA0` | `States::WaitForCutsceneLoaded::Update` |
| `0x963D80` | `States::WaitForDrivatarDataManagerReady::Update` |
| `0x963DE0` | `States::WaitForEndCondition::Update` |
| `0x95C4B0` | `States::WaitForEndCondition::WaitForEndCondition` |
| `0x9606E0` | `States::WaitForEvent::Enter?` |
| `0x963F80` | `States::WaitForEvent::Update` |
| `0x95C510` | `States::WaitForEvent::WaitForEvent` |
| `0x9607D0` | `States::WaitForFastTravelStreaming::Enter?` |
| `0x970410` | `States::WaitForFastTravelStreaming::Update_x2` |
| `0x9640B0` | `States::WaitForFileLoadingModule::Update` |
| `0x960880` | `States::WaitForFrame::Enter?_x2` |
| `0x964140` | `States::WaitForFrame::Update` |
| `0x95C5C0` | `States::WaitForFrame::WaitForFrame` |
| `0x95C660` | `States::WaitForFreeroamDrivatars::WaitForFreeroamDrivatars` |
| `0x9641D0` | `States::WaitForFullWeatherReady::Update` |
| `0x960900` | `States::WaitForGetRival::Enter?` |
| `0x964250` | `States::WaitForGetRival::Update` |
| `0x95C6C0` | `States::WaitForGetRival::WaitForGetRival` |
| `0x9642F0` | `States::WaitForGhostCars::Update` |
| `0x964340` | `States::WaitForGhostDownload::Update` |
| `0x9609B0` | `States::WaitForHUDInstructionActive::Enter?` |
| `0x964390` | `States::WaitForHUDInstructionActive::Update` |
| `0x95C750` | `States::WaitForHUDInstructionActive::WaitForHUDInstructionActive` |
| `0x960AF0` | `States::WaitForHUDMajorNotificationActive::Enter?` |
| `0x964410` | `States::WaitForHUDMajorNotificationActive::Update` |
| `0x95C800` | `States::WaitForHUDMajorNotificationActive::WaitForHUDMajorNotificationActive` |
| `0x964490` | `States::WaitForInstallStage::Update` |
| `0x95C8B0` | `States::WaitForInstallStage::WaitForInstallStage` |
| `0x964610` | `States::WaitForLoadingComplete::Update` |
| `0x960C30` | `States::WaitForLocalPlayerCarPositionStreaming::Enter?` |
| `0x9646F0` | `States::WaitForLocalPlayerCarPositionStreaming::Update` |
| `0x95C940` | `States::WaitForLocalPlayerCarPositionStreaming::WaitForLocalPlayerCarPositionStreaming` |
| `0x960C60` | `States::WaitForPause::Enter?` |
| `0x95C9B0` | `States::WaitForPause::WaitForPause` |
| `0x960D60` | `States::WaitForPlayerBucketRollOffDelay::Enter?` |
| `0x964DC0` | `States::WaitForPlayerBucketRollOffDelay::Update` |
| `0x95CB50` | `States::WaitForPlayerBucketRollOffDelay::WaitForPlayerBucketRollOffDelay` |
| `0x9650D0` | `States::WaitForPlayerCarLoaded::Update` |
| `0x960E20` | `States::WaitForPlayerCarReadyToRenderLOD::Enter?` |
| `0x965130` | `States::WaitForPlayerCarReadyToRenderLOD::Update` |
| `0x95CBE0` | `States::WaitForPlayerCarReadyToRenderLOD::WaitForPlayerCarReadyToRenderLOD` |
| `0x960EF0` | `States::WaitForPlayerCarTeleport::Enter?` |
| `0x965180` | `States::WaitForPlayerCarTeleport::Update` |
| `0x960F00` | `States::WaitForPropertyValue::Enter?` |
| `0x9651F0` | `States::WaitForPropertyValue::Update` |
| `0x95CC80` | `States::WaitForPropertyValue::WaitForPropertyValue` |
| `0x965230` | `States::WaitForRaceOptionsSetupComplete::Update` |
| `0x96D150` | `States::WaitForRecommendationVOToFinish::Enter?` |
| `0x96FD00` | `States::WaitForRecommendationVOToFinish::Update` |
| `0x968870` | `States::WaitForRecommendationVOToFinish::WaitForRecommendationVOToFinish` |
| `0x96D1D0` | `States::WaitForRecommendationVOToStart::Enter?` |
| `0x96FFB0` | `States::WaitForRecommendationVOToStart::Update` |
| `0x968990` | `States::WaitForRecommendationVOToStart::WaitForRecommendationVOToStart` |
| `0x970140` | `States::WaitForReplayLoaded::Update` |
| `0x96D210` | `States::WaitForRivalsHUD::Enter?` |
| `0x9701A0` | `States::WaitForRivalsHUD::Update` |
| `0x968A40` | `States::WaitForRivalsHUD::WaitForRivalsHUD` |
| `0x96D3A0` | `States::WaitForRoadTripDestinationReached::Enter?` |
| `0x970310` | `States::WaitForRoadTripDestinationReached::Update` |
| `0x968AE0` | `States::WaitForRoadTripDestinationReached::WaitForRoadTripDestinationReached` |
| `0x970370` | `States::WaitForScoreboardUpload::Update` |
| `0x96D5B0` | `States::WaitForSpeedCameraHUDFinish::Enter?` |
| `0x9703C0` | `States::WaitForSpeedCameraHUDFinish::Update` |
| `0x968B90` | `States::WaitForSpeedCameraHUDFinish::WaitForSpeedCameraHUDFinish` |
| `0x96D670` | `States::WaitForStreaming::Enter?` |
| `0x968C00` | `States::WaitForStreaming::WaitForStreaming` |
| `0x970450` | `States::WaitForTime::Update` |
| `0x968CD0` | `States::WaitForTime::WaitForTime` |
| `0x9704F0` | `States::WaitForTrackSwapComplete::Update` |
| `0x970530` | `States::WaitForTrafficToDespawn::Update` |
| `0x970700` | `States::WaitForUnconstrainedState::Update` |
| `0x96D910` | `States::WhiteFlash::Enter?` |
| `0x968D70` | `States::WhiteFlash::WhiteFlash` |
| `0x96DA60` | `States::WritePlayerStatistics::Enter?` |
