# Protocol Messages

Below is a list of all the message id's used in the ClashOfClans protocol.
Id's below 20000 are from client to server, above from server to client.

Messages are composed of several basic components:

### dword
* a 32 bit big endian integer

### string
* a dword followed by a sequence of utf-8 encoded characters
a string can have 3 states:
  * empty ( 0 bytes )
  * non-empty
  * undefined  ( length==0xFFFFFFFF )

### bool
* one byte
* multiple consecutive bools can be encoded in 1 byte

### qword
* a 64 bit big endian integer, mostly used for userid's


## Message List

| id  | [[name|Messages/name]] |
| --- | ---- |
| 10101 | [[Login|Messages/Login]] |
| 10102 | [[LoginUsingSession|Messages/LoginUsingSession]] |
| 10103 | [[CreateAccount|Messages/CreateAccount]] |
| 10107 | [[ClientCapabilities|Messages/ClientCapabilities]] |
| 10108 | [[KeepAlive|Messages/KeepAlive]] |
| 10112 | [[AuthenticationCheck|Messages/AuthenticationCheck]] |
| 10113 | [[SetDeviceToken|Messages/SetDeviceToken]] |
| 10116 | [[ResetAccount|Messages/ResetAccount]] |
| 10117 | [[ReportUser|Messages/ReportUser]] |
| 10118 | [[AccountSwitched|Messages/AccountSwitched]] |
| 10150 | [[AppleBillingRequest|Messages/AppleBillingRequest]] |
| 10151 | [[GoogleBillingRequest|Messages/GoogleBillingRequest]] |
| 10200 | [[CreateAvatar|Messages/CreateAvatar]] |
| 10201 | [[SelectAvatar|Messages/SelectAvatar]] |
| 10206 | [[SendChatToAvatar|Messages/SendChatToAvatar]] |
| 10212 | [[ChangeAvatarName|Messages/ChangeAvatarName]] |
| 10501 | [[AcceptFriend|Messages/AcceptFriend]] |
| 10502 | [[AddFriend|Messages/AddFriend]] |
| 10503 | [[AskForAddableFriends|Messages/AskForAddableFriends]] |
| 10504 | [[AskForFriendList|Messages/AskForFriendList]] |
| 10506 | [[RemoveFriend|Messages/RemoveFriend]] |
| 10507 | [[AddFriendByEmail|Messages/AddFriendByEmail]] |
| 10509 | [[AddFriendByAvatarNameAndCode|Messages/AddFriendByAvatarNameAndCode]] |
| 10512 | [[AskForPlayingGamecenterFriends|Messages/AskForPlayingGamecenterFriends]] |
| 10513 | [[AskForPlayingFacebookFriends|Messages/AskForPlayingFacebookFriends]] |
| 10901 | [[AskForMailList|Messages/AskForMailList]] |
| 10904 | [[TakeMailAttachments|Messages/TakeMailAttachments]] |
| 14101 | [[AttackResult|Messages/AttackResult]] |
| 14102 | [[EndClientTurn|Messages/EndClientTurn]] |
| 14104 | [[AskForTargetHomeList|Messages/AskForTargetHomeList]] |
| 14106 | [[AttackHome|Messages/AttackHome]] |
| 14108 | [[ChangeHomeName|Messages/ChangeHomeName]] |
| 14113 | [[VisitHome|Messages/VisitHome]] |
| 14114 | [[HomeBattleReplay|Messages/HomeBattleReplay]] |
| 14123 | [[AttackMatchedHome|Messages/AttackMatchedHome]] |
| 14134 | [[AttackNpc|Messages/AttackNpc]] |
| 14201 | [[BindFacebookAccount|Messages/BindFacebookAccount]] |
| 14211 | [[UnbindFacebookAccount|Messages/UnbindFacebookAccount]] |
| 14212 | [[BindGamecenterAccount|Messages/BindGamecenterAccount]] |
| 14262 | [[BindGoogleServiceAccount|Messages/BindGoogleServiceAccount]] |
| 14301 | [[CreateAlliance|Messages/CreateAlliance]] |
| 14302 | [[AskForAllianceData|Messages/AskForAllianceData]] |
| 14303 | [[AskForJoinableAlliancesList|Messages/AskForJoinableAlliancesList]] |
| 14305 | [[JoinAlliance|Messages/JoinAlliance]] |
| 14306 | [[ChangeAllianceMemberRole|Messages/ChangeAllianceMemberRole]] |
| 14307 | [[KickAllianceMember|Messages/KickAllianceMember]] |
| 14308 | [[LeaveAlliance|Messages/LeaveAlliance]] |
| 14309 | [[AskForAllianceUnitDonations|Messages/AskForAllianceUnitDonations]] |
| 14310 | [[DonateAllianceUnit|Messages/DonateAllianceUnit]] |
| 14315 | [[ChatToAllianceStream|Messages/ChatToAllianceStream]] |
| 14316 | [[ChangeAllianceSettings|Messages/ChangeAllianceSettings]] |
| 14317 | [[RequestJoinAlliance|Messages/RequestJoinAlliance]] |
| 14321 | [[RespondToAllianceJoinRequest|Messages/RespondToAllianceJoinRequest]] |
| 14322 | [[SendAllianceInvitation|Messages/SendAllianceInvitation]] |
| 14323 | [[JoinAllianceUsingInvitation|Messages/JoinAllianceUsingInvitation]] |
| 14324 | [[SearchAlliances|Messages/SearchAlliances]] |
| 14325 | [[AskForAvatarProfile|Messages/AskForAvatarProfile]] |
| 14330 | [[SendAllianceMail|Messages/SendAllianceMail]] |
| 14331 | [[HomeShareReplay|Messages/HomeShareReplay]] |
| 14401 | [[AskForAllianceRankingList|Messages/AskForAllianceRankingList]] |
| 14403 | [[AskForAvatarRankingList|Messages/AskForAvatarRankingList]] |
| 14404 | [[AskForAvatarLocalRankingList|Messages/AskForAvatarLocalRankingList]] |
| 14405 | [[AskForAvatarStream|Messages/AskForAvatarStream]] |
| 14418 | [[RemoveAvatarStreamEntry|Messages/RemoveAvatarStreamEntry]] |
| 14503 | [[AskForLeagueMemberList|Messages/AskForLeagueMemberList]] |
| 14715 | [[SendGlobalChatLine|Messages/SendGlobalChatLine]] |
| 16000 | [[LogicDeviceLinkCodeRequest|Messages/LogicDeviceLinkCodeRequest]] |
| 16001 | [[LogicDeviceLinkMenuClosed|Messages/LogicDeviceLinkMenuClosed]] |
| 16002 | [[LogicDeviceLinkEnterCode|Messages/LogicDeviceLinkEnterCode]] |
| 16003 | [[LogicDeviceLinkConfirmYes|Messages/LogicDeviceLinkConfirmYes]] |
| 20000 | [[Encryption|Messages/Encryption]] |
| 20101 | [[CreateAccountResult|Messages/CreateAccountResult]] |
| 20103 | [[LoginFailed|Messages/LoginFailed]] |
| 20104 | [[LoginOk|Messages/LoginOk]] |
| 20105 | [[FriendList|Messages/FriendList]] |
| 20106 | [[FriendListUpdate|Messages/FriendListUpdate]] |
| 20107 | [[AddableFriends|Messages/AddableFriends]] |
| 20108 | [[AddFriendFailed|Messages/AddFriendFailed]] |
| 20109 | [[FriendOnlineStatus|Messages/FriendOnlineStatus]] |
| 20110 | [[FriendLoggedIn|Messages/FriendLoggedIn]] |
| 20111 | [[FriendLoggedOut|Messages/FriendLoggedOut]] |
| 20117 | [[ReportUserStatus|Messages/ReportUserStatus]] |
| 20118 | [[ChatAccountBanStatus|Messages/ChatAccountBanStatus]] |
| 20121 | [[BillingRequestFailed|Messages/BillingRequestFailed]] |
| 20151 | [[AppleBillingProcessedByServer|Messages/AppleBillingProcessedByServer]] |
| 20152 | [[GoogleBillingProcessedByServer|Messages/GoogleBillingProcessedByServer]] |
| 20161 | [[ShutdownStarted|Messages/ShutdownStarted]] |
| 20171 | [[PersonalBreakStarted|Messages/PersonalBreakStarted]] |
| 20201 | [[AvatarData|Messages/AvatarData]] |
| 20202 | [[CreateAvatarFailed|Messages/CreateAvatarFailed]] |
| 20203 | [[CreateAvatarOk|Messages/CreateAvatarOk]] |
| 20205 | [[AvatarNameChangeFailed|Messages/AvatarNameChangeFailed]] |
| 20801 | [[Notification|Messages/Notification]] |
| 20903 | [[MailList|Messages/MailList]] |
| 24101 | [[OwnHomeData|Messages/OwnHomeData]] |
| 24103 | [[AttackHomeFailed|Messages/AttackHomeFailed]] |
| 24104 | [[OutOfSync|Messages/OutOfSync]] |
| 24105 | [[TargetHomeList|Messages/TargetHomeList]] |
| 24106 | [[AttackReportList|Messages/AttackReportList]] |
| 24107 | [[EnemyHomeData|Messages/EnemyHomeData]] |
| 24109 | [[HomeStatusList|Messages/HomeStatusList]] |
| 24111 | [[AvailableServerCommand|Messages/AvailableServerCommand]] |
| 24112 | [[WaitingToGoHome|Messages/WaitingToGoHome]] |
| 24113 | [[VisitedHomeData|Messages/VisitedHomeData]] |
| 24114 | [[HomeBattleReplayData|Messages/HomeBattleReplayData]] |
| 24115 | [[ServerError|Messages/ServerError]] |
| 24116 | [[HomeBattleReplayFailed|Messages/HomeBattleReplayFailed]] |
| 24133 | [[NpcData|Messages/NpcData]] |
| 24201 | [[FacebookAccountBound|Messages/FacebookAccountBound]] |
| 24202 | [[FacebookAccountAlreadyBound|Messages/FacebookAccountAlreadyBound]] |
| 24211 | [[GamecenterAccountBound|Messages/GamecenterAccountBound]] |
| 24212 | [[GamecenterAccountAlreadyBound|Messages/GamecenterAccountAlreadyBound]] |
| 24214 | [[FacebookAccountUnbound|Messages/FacebookAccountUnbound]] |
| 24261 | [[GoogleServiceAccountBound|Messages/GoogleServiceAccountBound]] |
| 24262 | [[GoogleServiceAccountAlreadyBound|Messages/GoogleServiceAccountAlreadyBound]] |
| 24301 | [[AllianceData|Messages/AllianceData]] |
| 24302 | [[AllianceJoinFailed|Messages/AllianceJoinFailed]] |
| 24303 | [[AllianceJoinOk|Messages/AllianceJoinOk]] |
| 24304 | [[JoinableAllianceList|Messages/JoinableAllianceList]] |
| 24305 | [[AllianceLeaveOk|Messages/AllianceLeaveOk]] |
| 24306 | [[ChangeAllianceMemberRoleOk|Messages/ChangeAllianceMemberRoleOk]] |
| 24307 | [[KickAllianceMemberOk|Messages/KickAllianceMemberOk]] |
| 24308 | [[AllianceMember|Messages/AllianceMember]] |
| 24309 | [[AllianceMemberRemoved|Messages/AllianceMemberRemoved]] |
| 24310 | [[AllianceList|Messages/AllianceList]] |
| 24311 | [[AllianceStream|Messages/AllianceStream]] |
| 24312 | [[AllianceStreamEntry|Messages/AllianceStreamEntry]] |
| 24318 | [[AllianceStreamEntryRemoved|Messages/AllianceStreamEntryRemoved]] |
| 24319 | [[AllianceJoinRequestOk|Messages/AllianceJoinRequestOk]] |
| 24320 | [[AllianceJoinRequestFailed|Messages/AllianceJoinRequestFailed]] |
| 24321 | [[AllianceInvitationSendFailed|Messages/AllianceInvitationSendFailed]] |
| 24322 | [[AllianceInvitationSentOk|Messages/AllianceInvitationSentOk]] |
| 24324 
| 24332 | [[AllianceCreateFailed|Messages/AllianceCreateFailed]] |
| 24333 | [[AllianceChangeFailed|Messages/AllianceChangeFailed]] |
| 24334 | [[AvatarProfile|Messages/AvatarProfile]] |
| 24335
| 24338
| 24401 | [[AllianceRankingList|Messages/AllianceRankingList]] |
| 24402
| 24403 | [[AvatarRankingList|Messages/AvatarRankingList]] |
| 24404 | [[AvatarLocalRankingList|Messages/AvatarLocalRankingList]] |
| 24411 | [[AvatarStream|Messages/AvatarStream]] |
| 24412 | [[AvatarStreamEntry|Messages/AvatarStreamEntry]] |
| 24418 | [[AvatarStreamEntryRemoved|Messages/AvatarStreamEntryRemoved]] |
| 24503 | [[LeagueMemberList|Messages/LeagueMemberList]] |
| 24715 | [[GlobalChatLine|Messages/GlobalChatLine]] |
| 25892 | [[Disconnected|Messages/Disconnected]] |
| 26002 | [[LogicDeviceLinkCodeResponse|Messages/LogicDeviceLinkCodeResponse]] |
| 26003 | [[LogicDeviceLinkNewDeviceLinked|Messages/LogicDeviceLinkNewDeviceLinked]] |
| 26004 | [[LogicDeviceLinkCodeDeactivated|Messages/LogicDeviceLinkCodeDeactivated]] |
| 26005 | [[LogicDeviceLinkResponse|Messages/LogicDeviceLinkResponse]] |
| 26007 | [[LogicDeviceLinkDone|Messages/LogicDeviceLinkDone]] |
| 26008 | [[LogicDeviceLinkError|Messages/LogicDeviceLinkError]] |



