### Store times avg (worsened):
| | | Base | Actual | Delta | Delta % |
| --- | --- | --- | --- | --- | --- |
| PostStore.AnalyticsPostCount | avg | 261ms | 532ms | 271ms | 103.63
| PostStore.SearchPostsForUser | avg | 132ms | 140ms | 8ms | 6.06
| ChannelStore.Autocomplete | avg | 374ms | 384ms | 10ms | 2.67
### Store times p99 (worsened):
| | | Base | Actual | Delta | Delta % |
| --- | --- | --- | --- | --- | --- |
| RoleStore.ChannelHigherScopedPermissions | p99 | 5ms | 21ms | 16ms | 323.23
| StatusStore.SaveOrUpdate | p99 | 6ms | 20ms | 14ms | 232.87
| LinkMetadataStore.Save | p99 | 5ms | 16ms | 11ms | 222.22
| ChannelStore.Save | p99 | 24ms | 67ms | 43ms | 182.77
| JobStore.GetCountByStatusAndType | p99 | 7ms | 16ms | 9ms | 127.66
| JobStore.UpdateStatus | p99 | 10ms | 21ms | 11ms | 113.66
| UserStore.GetProfilesNotInChannel | p99 | 5ms | 10ms | 5ms | 101.01
| PostStore.AnalyticsPostCount | p99 | 498ms | 995ms | 497ms | 99.90
| JobStore.UpdateStatusOptimistically | p99 | 7ms | 9ms | 2ms | 28.17
| StatusStore.SaveOrUpdateMany | p99 | 36ms | 46ms | 10ms | 27.68
| ThreadStore.GetThreadUnreadReplyCount | p99 | 13ms | 16ms | 3ms | 22.51
| UserStore.GetUnreadCount | p99 | 10ms | 12ms | 2ms | 20.22
| UserStore.AutocompleteUsersInChannel | p99 | 136ms | 140ms | 4ms | 2.95
### Store times avg (improved):
| | | Base | Actual | Delta | Delta % |
| --- | --- | --- | --- | --- | --- |
| ChannelStore.CreateSidebarCategory | avg | 11ms | 0s | -11ms | -99.53
| PluginStore.List | avg | 2ms | 0s | -2ms | -92.58
| ChannelStore.AutocompleteInTeamForSearch | avg | 38ms | 29ms | -9ms | -23.80
| UserStore.GetAllProfilesInChannel | avg | 118ms | 90ms | -28ms | -23.77
| ChannelStore.GetTeamChannels | avg | 40ms | 34ms | -6ms | -15.14
### Store times p99 (improved):
| | | Base | Actual | Delta | Delta % |
| --- | --- | --- | --- | --- | --- |
| PluginStore.List | p99 | 5ms | 0s | -5ms | -101.01
| ChannelStore.CreateSidebarCategory | p99 | 25ms | 0s | -25ms | -100.60
| BotStore.Get | p99 | 22ms | 5ms | -17ms | -76.23
| ChannelStore.GetTeamChannels | p99 | 99ms | 50ms | -49ms | -49.75
| UserStore.GetAllProfilesInChannel | p99 | 458ms | 247ms | -211ms | -46.05
| ChannelStore.GetMany | p99 | 9ms | 5ms | -4ms | -44.44
| PostStore.GetPostReminders | p99 | 9ms | 5ms | -4ms | -43.72
| UserStore.GetByUsername | p99 | 9ms | 5ms | -4ms | -43.24
| SessionStore.Remove | p99 | 9ms | 5ms | -4ms | -43.24
| ChannelStore.GetSidebarCategory | p99 | 37ms | 22ms | -15ms | -40.00
| UserStore.GetAllProfiles | p99 | 8ms | 5ms | -3ms | -39.10
| JobStore.GetNewestJobByStatusesAndType | p99 | 8ms | 5ms | -3ms | -37.34
| ChannelStore.CreateDirectChannel | p99 | 39ms | 25ms | -14ms | -36.21
| UserStore.Update | p99 | 15ms | 10ms | -5ms | -33.44
| WebhookStore.GetOutgoingByTeam | p99 | 15ms | 10ms | -5ms | -32.43
| ChannelMemberHistoryStore.LogJoinEvent | p99 | 7ms | 5ms | -2ms | -30.49
| ChannelStore.AutocompleteInTeamForSearch | p99 | 860ms | 602ms | -258ms | -30.00
| DraftStore.GetDraftsForUser | p99 | 7ms | 5ms | -2ms | -28.52
| ChannelStore.GetChannelsByUser | p99 | 7ms | 5ms | -2ms | -28.49
| StatusStore.Get | p99 | 7ms | 5ms | -2ms | -28.06
| ChannelStore.GetMemberForPost | p99 | 35ms | 27ms | -8ms | -23.10
| PostStore.GetPosts | p99 | 13ms | 10ms | -3ms | -22.31
| UserStore.UpdateFailedPasswordAttempts | p99 | 9ms | 7ms | -2ms | -22.29
| UserStore.Count | p99 | 20ms | 16ms | -4ms | -19.73
| ChannelStore.GetByName | p99 | 15ms | 12ms | -3ms | -19.59
| TeamStore.SaveMember | p99 | 39ms | 32ms | -7ms | -18.08
| SessionStore.Get | p99 | 11ms | 9ms | -2ms | -17.60
| PostStore.Get | p99 | 21ms | 19ms | -2ms | -9.66
| PostStore.GetPostsSince | p99 | 32ms | 30ms | -2ms | -6.32
| ChannelStore.UpdateSidebarCategories | p99 | 47ms | 45ms | -2ms | -4.27
### API times avg (worsened):
| | | Base | Actual | Delta | Delta % |
| --- | --- | --- | --- | --- | --- |
| patchPost | avg | 22ms | 26ms | 4ms | 18.07
| searchPostsInAllTeams | avg | 173ms | 197ms | 24ms | 13.84
| saveReaction | avg | 27ms | 30ms | 3ms | 11.22
| login | avg | 127ms | 137ms | 10ms | 7.87
| searchAllChannels | avg | 375ms | 385ms | 10ms | 2.67
| searchPostsInTeam | avg | 120ms | 122ms | 2ms | 1.66
### API times p99 (worsened):
| | | Base | Actual | Delta | Delta % |
| --- | --- | --- | --- | --- | --- |
| patchPost | p99 | 147ms | 355ms | 208ms | 141.26
| getChannelMembers | p99 | 5ms | 10ms | 5ms | 101.01
| autocompleteUsers | p99 | 94ms | 108ms | 14ms | 14.90
| getPostsForChannel | p99 | 185ms | 190ms | 5ms | 2.70
### API times avg (improved):
| | | Base | Actual | Delta | Delta % |
| --- | --- | --- | --- | --- | --- |
| createCategoryForTeamForUser | avg | 14ms | 0s | -14ms | -100.46
| getProfileImage | avg | 88ms | 30ms | -58ms | -65.84
| autocompleteChannelsForTeamForSearch | avg | 38ms | 29ms | -9ms | -23.63
| addTeamMember | avg | 581ms | 495ms | -86ms | -14.81
| deletePost | avg | 17ms | 15ms | -2ms | -11.85
| removeUserCustomStatus | avg | 241ms | 213ms | -28ms | -11.62
| createPost | avg | 106ms | 97ms | -9ms | -8.47
| logout | avg | 24ms | 22ms | -2ms | -8.36
| updateCategoriesForTeamForUser | avg | 39ms | 36ms | -3ms | -7.69
| createDirectChannel | avg | 398ms | 377ms | -21ms | -5.28
| addChannelMember | avg | 266ms | 254ms | -12ms | -4.52
| createChannel | avg | 304ms | 295ms | -9ms | -2.96
| uploadFileStream | avg | 427ms | 418ms | -9ms | -2.11
### API times p99 (improved):
| | | Base | Actual | Delta | Delta % |
| --- | --- | --- | --- | --- | --- |
| createCategoryForTeamForUser | p99 | 25ms | 0s | -25ms | -100.60
| logout | p99 | 93ms | 25ms | -68ms | -73.51
| getChannelUnread | p99 | 10ms | 5ms | -5ms | -52.54
| getProfileImage | p99 | 421ms | 237ms | -184ms | -43.66
| updateCategoriesForTeamForUser | p99 | 88ms | 50ms | -38ms | -43.38
| getCategoriesForTeamForUser | p99 | 17ms | 10ms | -7ms | -41.59
| getUser | p99 | 8ms | 5ms | -3ms | -38.22
| getChannelsForUser | p99 | 8ms | 5ms | -3ms | -37.75
| autocompleteChannelsForTeamForSearch | p99 | 860ms | 602ms | -258ms | -30.00
| uploadFileStream | p99 | 1.285s | 990ms | -295ms | -22.96
| getTeamsUnreadForUser | p99 | 18ms | 15ms | -3ms | -16.51
| getChannelMember | p99 | 21ms | 18ms | -3ms | -14.47
| searchGroupChannels | p99 | 23ms | 20ms | -3ms | -13.19
| getPostsForChannelAroundLastUnread | p99 | 75ms | 66ms | -9ms | -12.03
| getThreadsForUser | p99 | 17ms | 15ms | -2ms | -12.02
| createPost | p99 | 464ms | 441ms | -23ms | -4.96
| createDirectChannel | p99 | 972ms | 955ms | -17ms | -1.75
### Store times:
| | | Base | Actual | Delta | Delta % |
| --- | --- | --- | --- | --- | --- |
| AuditStore.Save |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 6ms| 5ms | -1ms | -17.150
| BotStore.Get |  Avg| 3ms| 2ms | -1ms | -31.225
| |  P99| 22ms| 5ms | -17ms | -76.233
| ChannelMemberHistoryStore.LogJoinEvent |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 7ms| 5ms | -2ms | -30.485
| ChannelStore.Autocomplete |  Avg| 374ms| 384ms | 10ms | 2.671
| |  P99| 985ms| 986ms | 1ms | 0.102
| ChannelStore.AutocompleteInTeamForSearch |  Avg| 38ms| 29ms | -9ms | -23.803
| |  P99| 860ms| 602ms | -258ms | -30.000
| ChannelStore.CreateDirectChannel |  Avg| 19ms| 18ms | -1ms | -5.370
| |  P99| 39ms| 25ms | -14ms | -36.207
| ChannelStore.CreateInitialSidebarCategories |  Avg| 11ms| 10ms | -1ms | -9.354
| |  P99| 25ms| 25ms | 0s | 0.000
| ChannelStore.CreateSidebarCategory |  Avg| 11ms| 0s | -11ms | -99.530
| |  P99| 25ms| 0s | -25ms | -100.604
| ChannelStore.Get |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 6ms| 5ms | -1ms | -16.204
| ChannelStore.GetAllChannelMembersForUser |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 9ms| 9ms | 0s | 0.000
| ChannelStore.GetAllChannelMembersNotifyPropsForChannel |  Avg| 7ms| 6ms | -1ms | -14.254
| |  P99| 33ms| 32ms | -1ms | -3.016
| ChannelStore.GetBoardChannel |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| ChannelStore.GetByName |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 15ms| 12ms | -3ms | -19.589
| ChannelStore.GetChannelUnread |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| ChannelStore.GetChannels |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| ChannelStore.GetChannelsByUser |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 7ms| 5ms | -2ms | -28.491
| ChannelStore.GetChannelsWithUnreadsAndWithMentions |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| ChannelStore.GetFileCount |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| ChannelStore.GetForPost |  Avg| 4ms| 4ms | 0s | 0.000
| |  P99| 7ms| 6ms | -1ms | -13.688
| ChannelStore.GetGuestCount |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 9ms| 8ms | -1ms | -10.981
| ChannelStore.GetMany |  Avg| 3ms| 2ms | -1ms | -39.936
| |  P99| 9ms| 5ms | -4ms | -44.445
| ChannelStore.GetMember |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| ChannelStore.GetMemberCount |  Avg| 7ms| 7ms | 0s | 0.000
| |  P99| 25ms| 25ms | 0s | 0.000
| ChannelStore.GetMemberForPost |  Avg| 22ms| 22ms | 0s | 0.000
| |  P99| 35ms| 27ms | -8ms | -23.103
| ChannelStore.GetMemberLastViewedAt |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| ChannelStore.GetMembers |  Avg| 3ms| 2ms | -1ms | -33.206
| |  P99| 5ms| 5ms | 0s | 0.000
| ChannelStore.GetMembersForUser |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| ChannelStore.GetMembersForUserWithPagination |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 10ms| 9ms | -1ms | -10.514
| ChannelStore.GetPinnedPostCount |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| ChannelStore.GetPublicChannelsForTeam |  Avg| 37ms| 36ms | -1ms | -2.738
| |  P99| 50ms| 50ms | 0s | 0.000
| ChannelStore.GetSidebarCategoriesForTeamForUser |  Avg| 5ms| 5ms | 0s | 0.000
| |  P99| 10ms| 10ms | 0s | 0.000
| ChannelStore.GetSidebarCategory |  Avg| 7ms| 6ms | -1ms | -13.640
| |  P99| 37ms| 22ms | -15ms | -40.001
| ChannelStore.GetTeamChannels |  Avg| 40ms| 34ms | -6ms | -15.143
| |  P99| 99ms| 50ms | -49ms | -49.746
| ChannelStore.IncrementMentionCount |  Avg| 1ms| 1ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| ChannelStore.Save |  Avg| 9ms| 9ms | 0s | 0.000
| |  P99| 24ms| 67ms | 43ms | 182.767
| ChannelStore.SaveMember |  Avg| 25ms| 25ms | 0s | 0.000
| |  P99| 50ms| 49ms | -1ms | -2.008
| ChannelStore.SearchGroupChannels |  Avg| 4ms| 4ms | 0s | 0.000
| |  P99| 20ms| 20ms | 0s | 0.000
| ChannelStore.UpdateLastViewedAt |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 6ms| 6ms | 0s | 0.000
| ChannelStore.UpdateSidebarCategories |  Avg| 21ms| 21ms | 0s | 0.000
| |  P99| 47ms| 45ms | -2ms | -4.267
| ChannelStore.UpdateSidebarChannelsByPreferences |  Avg| 1ms| 1ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| ClusterDiscoveryStore.SetLastPingAt |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| CommandWebhookStore.Cleanup |  Avg| 1ms| 1ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| DraftStore.Delete |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| DraftStore.DeleteDraftsAssociatedWithPost |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 9ms| 9ms | 0s | 0.000
| DraftStore.Get |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| DraftStore.GetDraftsForUser |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 7ms| 5ms | -2ms | -28.523
| DraftStore.Upsert |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| EmojiStore.GetByName |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| EmojiStore.GetMultipleByName |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| FileInfoStore.AttachToPost |  Avg| 5ms| 5ms | 0s | 0.000
| |  P99| 10ms| 10ms | 0s | 0.000
| FileInfoStore.Get |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| FileInfoStore.GetByIds |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| FileInfoStore.GetForPost |  Avg| 1ms| 1ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| FileInfoStore.Save |  Avg| 4ms| 4ms | 0s | 0.000
| |  P99| 6ms| 7ms | 1ms | 16.566
| FileInfoStore.SetContent |  Avg| 6ms| 6ms | 0s | 0.000
| |  P99| 10ms| 10ms | 0s | 0.000
| GroupStore.AdminRoleGroupsForSyncableMember |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| GroupStore.GetByName |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| GroupStore.GetGroups |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 6ms| 5ms | -1ms | -17.300
| JobStore.GetAllByStatus |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 6ms| 5ms | -1ms | -17.647
| JobStore.GetCountByStatusAndType |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 7ms| 16ms | 9ms | 127.660
| JobStore.GetNewestJobByStatusesAndType |  Avg| 3ms| 2ms | -1ms | -33.367
| |  P99| 8ms| 5ms | -3ms | -37.344
| JobStore.Save |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| JobStore.UpdateOptimistically |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 9ms| 9ms | 0s | 0.000
| JobStore.UpdateStatus |  Avg| 4ms| 4ms | 0s | 0.000
| |  P99| 10ms| 21ms | 11ms | 113.662
| JobStore.UpdateStatusOptimistically |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 7ms| 9ms | 2ms | 28.169
| LinkMetadataStore.Get |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| LinkMetadataStore.Save |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 5ms| 16ms | 11ms | 222.222
| PluginStore.List |  Avg| 2ms| 0s | -2ms | -92.581
| |  P99| 5ms| 0s | -5ms | -101.010
| PostAcknowledgementStore.GetForPost |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| PostAcknowledgementStore.GetForPosts |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 15ms| 15ms | 0s | 0.000
| PostPersistentNotificationStore.DeleteExpired |  Avg| 1ms| 2ms | 1ms | 73.332
| |  P99| 9ms| 9ms | 0s | 0.000
| PostPersistentNotificationStore.Get |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 9ms| 10ms | 1ms | 10.782
| PostPersistentNotificationStore.GetSingle |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| PostPriorityStore.GetForPostWithContext |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| PostPriorityStore.GetForPosts |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 15ms| 15ms | 0s | 0.000
| PostStore.AnalyticsPostCount |  Avg| 261ms| 532ms | 271ms | 103.633
| |  P99| 498ms| 995ms | 497ms | 99.899
| PostStore.Delete |  Avg| 12ms| 11ms | -1ms | -8.313
| |  P99| 25ms| 25ms | 0s | 0.000
| PostStore.Get |  Avg| 5ms| 5ms | 0s | 0.000
| |  P99| 21ms| 19ms | -2ms | -9.657
| PostStore.GetEtag |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 9ms| 8ms | -1ms | -11.549
| PostStore.GetMaxPostSize |  Avg| 0s| 0s | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| PostStore.GetPostIdAfterTime |  Avg| 1ms| 1ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| PostStore.GetPostReminderMetadata |  Avg| 5ms| 5ms | 0s | 0.000
| |  P99| 10ms| 10ms | 0s | 0.000
| PostStore.GetPostReminders |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 9ms| 5ms | -4ms | -43.716
| PostStore.GetPosts |  Avg| 4ms| 4ms | 0s | 0.000
| |  P99| 13ms| 10ms | -3ms | -22.309
| PostStore.GetPostsAfter |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 8ms| 8ms | 0s | 0.000
| PostStore.GetPostsBefore |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 10ms| 10ms | 0s | 0.000
| PostStore.GetPostsByThread |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 10ms| 10ms | 0s | 0.000
| PostStore.GetPostsSince |  Avg| 6ms| 6ms | 0s | 0.000
| |  P99| 32ms| 30ms | -2ms | -6.323
| PostStore.GetSingle |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| PostStore.GetVisiblePostIdAroundTime |  Avg| 1ms| 1ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| PostStore.InvalidateLastPostTimeCache |  Avg| 0s| 0s | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| PostStore.Save |  Avg| 9ms| 9ms | 0s | 0.000
| |  P99| 24ms| 24ms | 0s | 0.000
| PostStore.SearchPostsForUser |  Avg| 132ms| 140ms | 8ms | 6.060
| |  P99| 977ms| 983ms | 6ms | 0.614
| PostStore.SetPostReminder |  Avg| 5ms| 5ms | 0s | 0.000
| |  P99| 10ms| 10ms | 0s | 0.000
| PostStore.Update |  Avg| 11ms| 11ms | 0s | 0.000
| |  P99| 25ms| 25ms | 0s | 0.000
| PreferenceStore.DeleteCategoryAndName |  Avg| 1ms| 1ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| PreferenceStore.Get |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 8ms| 8ms | 0s | 0.000
| PreferenceStore.GetAll |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 9ms| 9ms | 0s | 0.000
| PreferenceStore.Save |  Avg| 5ms| 5ms | 0s | 0.000
| |  P99| 10ms| 10ms | 0s | 0.000
| ProductNoticesStore.ClearOldNotices |  Avg| 6ms| 7ms | 1ms | 15.746
| |  P99| 10ms| 10ms | 0s | 0.000
| PropertyFieldStore.GetForGroup |  Avg| 7ms| 8ms | 1ms | 14.838
| |  P99| 10ms| 10ms | 0s | 0.000
| PropertyFieldStore.SearchPropertyFields |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| PropertyGroupStore.Get |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| PropertyValueStore.SearchPropertyValues |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| ReactionStore.GetForPost |  Avg| 3ms| 2ms | -1ms | -39.519
| |  P99| 8ms| 7ms | -1ms | -12.806
| RoleStore.ChannelHigherScopedPermissions |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 5ms| 21ms | 16ms | 323.232
| RoleStore.GetByNames |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| ScheduledPostStore.CreateScheduledPost |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| ScheduledPostStore.GetMaxMessageSize |  Avg| 0s| 0s | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| ScheduledPostStore.GetPendingScheduledPosts |  Avg| 1ms| 1ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| ScheduledPostStore.GetScheduledPostsForUser |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| ScheduledPostStore.UpdateOldScheduledPosts |  Avg| 1ms| 1ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| SessionStore.Get |  Avg| 4ms| 4ms | 0s | 0.000
| |  P99| 11ms| 9ms | -2ms | -17.598
| SessionStore.GetLRUSessions |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| SessionStore.GetSessionsExpired |  Avg| 5ms| 4ms | -1ms | -20.459
| |  P99| 10ms| 10ms | 0s | 0.000
| SessionStore.GetSessionsWithActiveDeviceIds |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 9ms| 9ms | 0s | 0.000
| SessionStore.Remove |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 9ms| 5ms | -4ms | -43.243
| SessionStore.Save |  Avg| 6ms| 6ms | 0s | 0.000
| |  P99| 10ms| 10ms | 0s | 0.000
| SessionStore.UpdateLastActivityAt |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| StatusStore.Get |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 7ms| 5ms | -2ms | -28.063
| StatusStore.GetByIds |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| StatusStore.SaveOrUpdate |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 6ms| 20ms | 14ms | 232.874
| StatusStore.SaveOrUpdateMany |  Avg| 7ms| 8ms | 1ms | 14.434
| |  P99| 36ms| 46ms | 10ms | 27.681
| StatusStore.UpdateExpiredDNDStatuses |  Avg| 1ms| 1ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| StatusStore.UpdateLastActivityAt |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| SystemStore.GetByName |  Avg| 1ms| 1ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| TeamStore.Get |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| TeamStore.GetActiveMemberCount |  Avg| 31ms| 30ms | -1ms | -3.268
| |  P99| 50ms| 50ms | 0s | 0.000
| TeamStore.GetAllPage |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| TeamStore.GetChannelUnreadsForAllTeams |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| TeamStore.GetMember |  Avg| 2ms| 1ms | -1ms | -58.798
| |  P99| 5ms| 5ms | 0s | 0.000
| TeamStore.GetTeamsByUserId |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| TeamStore.GetTeamsForUser |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| TeamStore.GetTotalMemberCount |  Avg| 31ms| 30ms | -1ms | -3.261
| |  P99| 50ms| 50ms | 0s | 0.000
| TeamStore.SaveMember |  Avg| 20ms| 19ms | -1ms | -5.092
| |  P99| 39ms| 32ms | -7ms | -18.081
| TemporaryPostStore.GetExpiredPosts |  Avg| 2ms| 1ms | -1ms | -62.727
| |  P99| 5ms| 5ms | 0s | 0.000
| ThreadStore.Get |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| ThreadStore.GetMembershipForUser |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| ThreadStore.GetTeamsUnreadForUser |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 9ms| 9ms | 0s | 0.000
| ThreadStore.GetThreadFollowers |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 6ms | 1ms | 20.040
| ThreadStore.GetThreadForUser |  Avg| 5ms| 5ms | 0s | 0.000
| |  P99| 14ms| 14ms | 0s | 0.000
| ThreadStore.GetThreadUnreadReplyCount |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 13ms| 16ms | 3ms | 22.510
| ThreadStore.GetThreadsForUser |  Avg| 4ms| 4ms | 0s | 0.000
| |  P99| 16ms| 15ms | -1ms | -6.267
| ThreadStore.GetTotalThreads |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 7ms| 6ms | -1ms | -15.098
| ThreadStore.GetTotalUnreadMentions |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 9ms| 9ms | 0s | 0.000
| ThreadStore.GetTotalUnreadThreads |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 7ms| 6ms | -1ms | -13.496
| ThreadStore.GetTotalUnreadUrgentMentions |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 7ms| 6ms | -1ms | -14.983
| ThreadStore.MaintainMembership |  Avg| 4ms| 4ms | 0s | 0.000
| |  P99| 10ms| 10ms | 0s | 0.000
| ThreadStore.MarkAllAsReadByChannels |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| ThreadStore.MarkAllAsReadByTeam |  Avg| 4ms| 4ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| ThreadStore.MarkAsRead |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| ThreadStore.UpdateMembership |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| TokenStore.Cleanup |  Avg| 1ms| 1ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| UserAccessTokenStore.GetByToken |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| UserStore.AutocompleteUsersInChannel |  Avg| 30ms| 30ms | 0s | 0.000
| |  P99| 136ms| 140ms | 4ms | 2.950
| UserStore.Count |  Avg| 9ms| 9ms | 0s | 0.000
| |  P99| 20ms| 16ms | -4ms | -19.729
| UserStore.Get |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| UserStore.GetAllProfiles |  Avg| 3ms| 2ms | -1ms | -36.749
| |  P99| 8ms| 5ms | -3ms | -39.098
| UserStore.GetAllProfilesInChannel |  Avg| 118ms| 90ms | -28ms | -23.768
| |  P99| 458ms| 247ms | -211ms | -46.049
| UserStore.GetByUsername |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 9ms| 5ms | -4ms | -43.243
| UserStore.GetForLogin |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| UserStore.GetMany |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| UserStore.GetProfileByIds |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| UserStore.GetProfilesByUsernames |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| UserStore.GetProfilesInChannel |  Avg| 96ms| 97ms | 1ms | 1.038
| |  P99| 241ms| 243ms | 2ms | 0.829
| UserStore.GetProfilesNotInChannel |  Avg| 4ms| 4ms | 0s | 0.000
| |  P99| 5ms| 10ms | 5ms | 101.010
| UserStore.GetUnreadCount |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 10ms| 12ms | 2ms | 20.224
| UserStore.IsEmpty |  Avg| 1ms| 1ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| UserStore.Save |  Avg| 105ms| 105ms | 0s | 0.000
| |  P99| 247ms| 247ms | 0s | 0.000
| UserStore.Search |  Avg| 15ms| 15ms | 0s | 0.000
| |  P99| 49ms| 49ms | 0s | 0.000
| UserStore.TryIncrementFailedPasswordAttempts |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 8ms| 7ms | -1ms | -12.618
| UserStore.Update |  Avg| 6ms| 6ms | 0s | 0.000
| |  P99| 15ms| 10ms | -5ms | -33.444
| UserStore.UpdateFailedPasswordAttempts |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 9ms| 7ms | -2ms | -22.285
| UserStore.UpdateLastLogin |  Avg| 4ms| 4ms | 0s | 0.000
| |  P99| 9ms| 8ms | -1ms | -10.697
| UserStore.UpdateUpdateAt |  Avg| 4ms| 4ms | 0s | 0.000
| |  P99| 10ms| 9ms | -1ms | -10.477
| UserTermsOfServiceStore.GetByUser |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| WebhookStore.GetOutgoingByTeam |  Avg| 4ms| 3ms | -1ms | -27.768
| |  P99| 15ms| 10ms | -5ms | -32.428
### API times:
| | | Base | Actual | Delta | Delta % |
| --- | --- | --- | --- | --- | --- |
| addChannelMember | Avg| 266ms| 254ms | -12ms | -4.517
| | P99| 496ms| 495ms | -1ms | -0.202
| addTeamMember | Avg| 581ms| 495ms | -86ms | -14.812
| | P99| 994ms| 989ms | -5ms | -0.503
| autocompleteChannelsForTeamForSearch | Avg| 38ms| 29ms | -9ms | -23.627
| | P99| 860ms| 602ms | -258ms | -30.000
| autocompleteUsers | Avg| 26ms| 26ms | 0s | 0.000
| | P99| 94ms| 108ms | 14ms | 14.896
| createCategoryForTeamForUser | Avg| 14ms| 0s | -14ms | -100.464
| | P99| 25ms| 0s | -25ms | -100.604
| createChannel | Avg| 304ms| 295ms | -9ms | -2.965
| | P99| 498ms| 498ms | 0s | 0.000
| createDirectChannel | Avg| 398ms| 377ms | -21ms | -5.279
| | P99| 972ms| 955ms | -17ms | -1.749
| createGroupChannel | Avg| 622ms| 625ms | 3ms | 0.483
| | P99| 994ms| 994ms | 0s | 0.000
| createPost | Avg| 106ms| 97ms | -9ms | -8.470
| | P99| 464ms| 441ms | -23ms | -4.958
| createSchedulePost | Avg| 4ms| 3ms | -1ms | -26.281
| | P99| 10ms| 9ms | -1ms | -10.332
| createUser | Avg| 117ms| 117ms | 0s | 0.000
| | P99| 249ms| 249ms | 0s | 0.000
| deleteDraft | Avg| 2ms| 2ms | 0s | 0.000
| | P99| 8ms| 7ms | -1ms | -12.406
| deletePost | Avg| 17ms| 15ms | -2ms | -11.854
| | P99| 25ms| 25ms | 0s | 0.000
| followThreadByUser | Avg| 12ms| 12ms | 0s | 0.000
| | P99| 25ms| 25ms | 0s | 0.000
| getAllTeams | Avg| 3ms| 3ms | 0s | 0.000
| | P99| 10ms| 10ms | 0s | 0.000
| getCategoriesForTeamForUser | Avg| 6ms| 5ms | -1ms | -17.659
| | P99| 17ms| 10ms | -7ms | -41.590
| getChannel | Avg| 6ms| 5ms | -1ms | -18.157
| | P99| 10ms| 10ms | 0s | 0.000
| getChannelMember | Avg| 5ms| 5ms | 0s | 0.000
| | P99| 21ms| 18ms | -3ms | -14.467
| getChannelMembers | Avg| 4ms| 5ms | 1ms | 26.592
| | P99| 5ms| 10ms | 5ms | 101.010
| getChannelMembersForTeamForUser | Avg| 3ms| 3ms | 0s | 0.000
| | P99| 6ms| 5ms | -1ms | -17.553
| getChannelMembersForUser | Avg| 4ms| 4ms | 0s | 0.000
| | P99| 10ms| 9ms | -1ms | -10.298
| getChannelStats | Avg| 1ms| 1ms | 0s | 0.000
| | P99| 23ms| 22ms | -1ms | -4.440
| getChannelUnread | Avg| 3ms| 3ms | 0s | 0.000
| | P99| 10ms| 5ms | -5ms | -52.539
| getChannelsForTeamForUser | Avg| 3ms| 3ms | 0s | 0.000
| | P99| 6ms| 5ms | -1ms | -17.921
| getChannelsForUser | Avg| 3ms| 3ms | 0s | 0.000
| | P99| 8ms| 5ms | -3ms | -37.747
| getClientConfig | Avg| 4ms| 3ms | -1ms | -26.212
| | P99| 10ms| 10ms | 0s | 0.000
| getDrafts | Avg| 3ms| 3ms | 0s | 0.000
| | P99| 9ms| 8ms | -1ms | -11.122
| getFilePreview | Avg| 42ms| 42ms | 0s | 0.000
| | P99| 96ms| 96ms | 0s | 0.000
| getFileThumbnail | Avg| 41ms| 41ms | 0s | 0.000
| | P99| 94ms| 93ms | -1ms | -1.065
| getPostThread | Avg| 14ms| 13ms | -1ms | -7.240
| | P99| 25ms| 25ms | 0s | 0.000
| getPostsForChannel | Avg| 20ms| 20ms | 0s | 0.000
| | P99| 185ms| 190ms | 5ms | 2.696
| getPostsForChannelAroundLastUnread | Avg| 22ms| 21ms | -1ms | -4.631
| | P99| 75ms| 66ms | -9ms | -12.030
| getPreferences | Avg| 3ms| 3ms | 0s | 0.000
| | P99| 9ms| 9ms | 0s | 0.000
| getProfileImage | Avg| 88ms| 30ms | -58ms | -65.843
| | P99| 421ms| 237ms | -184ms | -43.664
| getPublicChannelsForTeam | Avg| 38ms| 37ms | -1ms | -2.663
| | P99| 50ms| 50ms | 0s | 0.000
| getTeamMember | Avg| 2ms| 2ms | 0s | 0.000
| | P99| 5ms| 5ms | 0s | 0.000
| getTeamMembersForUser | Avg| 3ms| 3ms | 0s | 0.000
| | P99| 10ms| 9ms | -1ms | -10.504
| getTeamScheduledPosts | Avg| 5ms| 5ms | 0s | 0.000
| | P99| 10ms| 10ms | 0s | 0.000
| getTeamStats | Avg| 31ms| 31ms | 0s | 0.000
| | P99| 50ms| 50ms | 0s | 0.000
| getTeamsForUser | Avg| 3ms| 3ms | 0s | 0.000
| | P99| 6ms| 5ms | -1ms | -15.832
| getTeamsUnreadForUser | Avg| 4ms| 4ms | 0s | 0.000
| | P99| 18ms| 15ms | -3ms | -16.509
| getThreadsForUser | Avg| 4ms| 4ms | 0s | 0.000
| | P99| 17ms| 15ms | -2ms | -12.016
| getUser | Avg| 3ms| 2ms | -1ms | -39.046
| | P99| 8ms| 5ms | -3ms | -38.222
| getUserStatus | Avg| 0s| 0s | 0s | 0.000
| | P99| 5ms| 5ms | 0s | 0.000
| getUserStatusesByIds | Avg| 1ms| 1ms | 0s | 0.000
| | P99| 5ms| 5ms | 0s | 0.000
| getUsers | Avg| 13ms| 12ms | -1ms | -7.969
| | P99| 207ms| 207ms | 0s | 0.000
| getUsersByIds | Avg| 1ms| 1ms | 0s | 0.000
| | P99| 5ms| 5ms | 0s | 0.000
| getUsersByNames | Avg| 3ms| 3ms | 0s | 0.000
| | P99| 5ms| 5ms | 0s | 0.000
| getWebappPlugins | Avg| 0s| 0s | 0s | 0.000
| | P99| 5ms| 5ms | 0s | 0.000
| login | Avg| 127ms| 137ms | 10ms | 7.870
| | P99| 248ms| 248ms | 0s | 0.000
| logout | Avg| 24ms| 22ms | -2ms | -8.361
| | P99| 93ms| 25ms | -68ms | -73.513
| patchPost | Avg| 22ms| 26ms | 4ms | 18.068
| | P99| 147ms| 355ms | 208ms | 141.256
| removeUserCustomStatus | Avg| 241ms| 213ms | -28ms | -11.616
| | P99| 494ms| 494ms | 0s | 0.000
| root | Avg| 1ms| 1ms | 0s | 0.000
| | P99| 5ms| 5ms | 0s | 0.000
| saveReaction | Avg| 27ms| 30ms | 3ms | 11.220
| | P99| 50ms| 50ms | 0s | 0.000
| searchAllChannels | Avg| 375ms| 385ms | 10ms | 2.668
| | P99| 985ms| 986ms | 1ms | 0.102
| searchGroupChannels | Avg| 5ms| 4ms | -1ms | -21.797
| | P99| 23ms| 20ms | -3ms | -13.192
| searchPostsInAllTeams | Avg| 173ms| 197ms | 24ms | 13.838
| | P99| 994ms| 987ms | -7ms | -0.704
| searchPostsInTeam | Avg| 120ms| 122ms | 2ms | 1.662
| | P99| 985ms| 993ms | 8ms | 0.812
| searchUsers | Avg| 16ms| 15ms | -1ms | -6.256
| | P99| 49ms| 49ms | 0s | 0.000
| setPostReminder | Avg| 26ms| 26ms | 0s | 0.000
| | P99| 50ms| 49ms | -1ms | -2.018
| submitPerformanceReport | Avg| 0s| 0s | 0s | 0.000
| | P99| 5ms| 5ms | 0s | 0.000
| unfollowThreadByUser | Avg| 12ms| 11ms | -1ms | -8.695
| | P99| 25ms| 25ms | 0s | 0.000
| updateCategoriesForTeamForUser | Avg| 39ms| 36ms | -3ms | -7.688
| | P99| 88ms| 50ms | -38ms | -43.382
| updatePreferences | Avg| 6ms| 6ms | 0s | 0.000
| | P99| 10ms| 10ms | 0s | 0.000
| updateReadStateAllThreadsByUser | Avg| 4ms| 4ms | 0s | 0.000
| | P99| 5ms| 5ms | 0s | 0.000
| updateReadStateThreadByUser | Avg| 29ms| 29ms | 0s | 0.000
| | P99| 50ms| 50ms | 0s | 0.000
| updateUserCustomStatus | Avg| 0s| 0s | 0s | 0.000
| | P99| 5ms| 5ms | 0s | 0.000
| uploadFileStream | Avg| 427ms| 418ms | -9ms | -2.110
| | P99| 1.285s| 990ms | -295ms | -22.957
| upsertDraft | Avg| 4ms| 3ms | -1ms | -27.345
| | P99| 10ms| 10ms | 0s | 0.000
| viewChannel | Avg| 12ms| 12ms | 0s | 0.000
| | P99| 25ms| 25ms | 0s | 0.000
