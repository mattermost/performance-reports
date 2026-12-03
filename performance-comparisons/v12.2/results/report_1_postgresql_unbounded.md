### Store times avg (worsened):
| | | Base | Actual | Delta | Delta % |
| --- | --- | --- | --- | --- | --- |
| TemporaryPostStore.GetExpiredPosts | avg | 1ms | 10ms | 9ms | 615.65
| RoleStore.GetByNames | avg | 7ms | 30ms | 23ms | 323.39
| PreferenceStore.DeleteCategoryAndName | avg | 2ms | 6ms | 4ms | 206.18
| RoleStore.ChannelHigherScopedPermissions | avg | 5ms | 13ms | 8ms | 161.04
| ChannelStore.GetMembers | avg | 9ms | 17ms | 8ms | 85.25
| SessionStore.GetSessionsExpired | avg | 3ms | 5ms | 2ms | 74.22
| DraftStore.DeleteDraftsAssociatedWithPost | avg | 5ms | 9ms | 4ms | 73.69
| PostStore.SetPostReminder | avg | 6ms | 9ms | 3ms | 49.64
| EmojiStore.GetMultipleByName | avg | 6ms | 9ms | 3ms | 49.35
| ChannelStore.GetTeamChannels | avg | 39ms | 58ms | 19ms | 48.48
| PostStore.SearchPostsForUser | avg | 521ms | 749ms | 228ms | 43.79
| PostStore.AnalyticsPostCount | avg | 299ms | 402ms | 103ms | 34.41
| ChannelStore.SearchGroupChannels | avg | 9ms | 12ms | 3ms | 31.91
| TeamStore.GetTotalMemberCount | avg | 30ms | 39ms | 9ms | 29.95
| ChannelStore.GetMember | avg | 8ms | 10ms | 2ms | 23.67
| ChannelStore.Get | avg | 9ms | 11ms | 2ms | 21.87
| ChannelStore.UpdateSidebarCategories | avg | 56ms | 68ms | 12ms | 21.61
| TeamStore.GetActiveMemberCount | avg | 40ms | 48ms | 8ms | 20.12
| ChannelStore.AutocompleteInTeamForSearch | avg | 43ms | 48ms | 5ms | 11.70
| ChannelStore.GetPublicChannelsForTeam | avg | 45ms | 50ms | 5ms | 11.15
| ChannelStore.Autocomplete | avg | 418ms | 440ms | 22ms | 5.26
### Store times p99 (worsened):
| | | Base | Actual | Delta | Delta % |
| --- | --- | --- | --- | --- | --- |
| TemporaryPostStore.GetExpiredPosts | p99 | 5ms | 229ms | 224ms | 4525.25
| PreferenceStore.DeleteCategoryAndName | p99 | 8ms | 154ms | 146ms | 1946.57
| ChannelStore.GetMembers | p99 | 49ms | 240ms | 191ms | 389.80
| SessionStore.GetSessionsExpired | p99 | 10ms | 47ms | 37ms | 381.44
| DraftStore.DeleteDraftsAssociatedWithPost | p99 | 37ms | 154ms | 117ms | 312.02
| PostStore.GetPostReminders | p99 | 5ms | 20ms | 15ms | 303.03
| RoleStore.ChannelHigherScopedPermissions | p99 | 24ms | 88ms | 64ms | 265.91
| ChannelStore.GetTeamChannels | p99 | 92ms | 234ms | 142ms | 154.35
| PropertyGroupStore.Get | p99 | 9ms | 23ms | 14ms | 153.85
| PostStore.Delete | p99 | 75ms | 154ms | 79ms | 105.33
| ScheduledPostStore.UpdateOldScheduledPosts | p99 | 10ms | 20ms | 10ms | 105.08
| EmojiStore.GetMultipleByName | p99 | 48ms | 96ms | 48ms | 99.48
| PostStore.AnalyticsPostCount | p99 | 498ms | 985ms | 487ms | 97.89
| TeamStore.GetTotalMemberCount | p99 | 50ms | 98ms | 48ms | 96.59
| ChannelStore.GetByName | p99 | 18ms | 35ms | 17ms | 95.15
| ScheduledPostStore.GetPendingScheduledPosts | p99 | 43ms | 82ms | 39ms | 91.23
| JobStore.UpdateStatusOptimistically | p99 | 26ms | 49ms | 23ms | 89.32
| UserStore.GetByUsername | p99 | 49ms | 85ms | 36ms | 72.73
| ChannelStore.UpdateSidebarCategories | p99 | 272ms | 448ms | 176ms | 64.59
| FileInfoStore.SetContent | p99 | 77ms | 113ms | 36ms | 46.99
| StatusStore.UpdateExpiredDNDStatuses | p99 | 21ms | 30ms | 9ms | 42.25
| ChannelStore.Get | p99 | 121ms | 171ms | 50ms | 41.31
| JobStore.GetCountByStatusAndType | p99 | 51ms | 70ms | 19ms | 37.25
| ChannelStore.GetMemberForPost | p99 | 100ms | 134ms | 34ms | 34.11
| ChannelStore.GetPublicChannelsForTeam | p99 | 171ms | 226ms | 55ms | 32.26
| ChannelStore.SaveMember | p99 | 67ms | 83ms | 16ms | 24.04
| UserStore.Search | p99 | 117ms | 145ms | 28ms | 23.86
| ThreadStore.Get | p99 | 47ms | 56ms | 9ms | 19.05
| PropertyFieldStore.SearchPropertyFields | p99 | 11ms | 13ms | 2ms | 18.56
| JobStore.Save | p99 | 38ms | 45ms | 7ms | 18.48
| SessionStore.Get | p99 | 49ms | 58ms | 9ms | 18.33
| PostStore.SetPostReminder | p99 | 41ms | 48ms | 7ms | 17.18
| PropertyValueStore.SearchPropertyValues | p99 | 12ms | 14ms | 2ms | 16.84
| RoleStore.GetByNames | p99 | 85ms | 97ms | 12ms | 14.20
| ChannelStore.Save | p99 | 151ms | 172ms | 21ms | 13.91
| UserStore.Count | p99 | 81ms | 90ms | 9ms | 11.08
| TeamStore.SaveMember | p99 | 28ms | 31ms | 3ms | 10.64
| PostPersistentNotificationStore.Get | p99 | 38ms | 42ms | 4ms | 10.53
| UserAccessTokenStore.GetByToken | p99 | 40ms | 44ms | 4ms | 10.13
| ChannelStore.SearchGroupChannels | p99 | 90ms | 97ms | 7ms | 7.77
| PostStore.GetPostsSince | p99 | 88ms | 93ms | 5ms | 5.66
| UserStore.GetUnreadCount | p99 | 36ms | 38ms | 2ms | 5.54
| ClusterDiscoveryStore.SetLastPingAt | p99 | 71ms | 74ms | 3ms | 4.25
| ChannelStore.GetMemberLastViewedAt | p99 | 71ms | 74ms | 3ms | 4.21
| ChannelStore.GetChannels | p99 | 84ms | 87ms | 3ms | 3.58
| DraftStore.Get | p99 | 91ms | 93ms | 2ms | 2.20
| UserStore.Update | p99 | 119ms | 121ms | 2ms | 1.68
| UserStore.GetProfilesInChannel | p99 | 233ms | 236ms | 3ms | 1.29
### Store times avg (improved):
| | | Base | Actual | Delta | Delta % |
| --- | --- | --- | --- | --- | --- |
| FileInfoStore.DeleteForPost | avg | 7ms | 0s | -7ms | -98.95
| TokenStore.Cleanup | avg | 27ms | 1ms | -26ms | -95.31
| CommandWebhookStore.Cleanup | avg | 31ms | 1ms | -30ms | -95.24
| PluginStore.List | avg | 4ms | 0s | -4ms | -89.04
| PropertyFieldStore.GetForGroup | avg | 187ms | 74ms | -113ms | -60.40
| UserAccessTokenStore.GetExpiredBefore | avg | 4ms | 2ms | -2ms | -44.89
| UserStore.GetProfilesNotInChannel | avg | 12ms | 8ms | -4ms | -34.12
| UserStore.GetAllProfilesInChannel | avg | 80ms | 53ms | -27ms | -33.96
| ScheduledPostStore.CreateScheduledPost | avg | 10ms | 7ms | -3ms | -29.94
| ChannelStore.GetMany | avg | 10ms | 7ms | -3ms | -28.73
| ChannelStore.GetAllChannelMembersNotifyPropsForChannel | avg | 13ms | 10ms | -3ms | -23.02
| StatusStore.SaveOrUpdateMany | avg | 14ms | 11ms | -3ms | -21.41
| ChannelStore.CreateSidebarCategory | avg | 26ms | 21ms | -5ms | -19.32
| ChannelStore.GetSidebarCategory | avg | 14ms | 12ms | -2ms | -14.08
| ChannelStore.CreateDirectChannel | avg | 33ms | 29ms | -4ms | -12.25
| PostStore.Save | avg | 20ms | 18ms | -2ms | -9.80
### Store times p99 (improved):
| | | Base | Actual | Delta | Delta % |
| --- | --- | --- | --- | --- | --- |
| FileInfoStore.DeleteForPost | p99 | 10ms | 0s | -10ms | -100.43
| PluginStore.List | p99 | 163ms | 0s | -163ms | -100.02
| CommandWebhookStore.Cleanup | p99 | 244ms | 5ms | -239ms | -97.95
| TokenStore.Cleanup | p99 | 244ms | 5ms | -239ms | -97.95
| UserStore.GetProfilesNotInChannel | p99 | 92ms | 24ms | -68ms | -73.91
| BotStore.Get | p99 | 23ms | 9ms | -14ms | -61.54
| UserStore.GetMany | p99 | 20ms | 8ms | -12ms | -59.40
| PostStore.GetPostReminderMetadata | p99 | 145ms | 63ms | -82ms | -56.55
| PostPersistentNotificationStore.DeleteExpired | p99 | 76ms | 36ms | -40ms | -52.63
| PropertyFieldStore.GetForGroup | p99 | 496ms | 241ms | -255ms | -51.45
| ScheduledPostStore.CreateScheduledPost | p99 | 157ms | 80ms | -77ms | -49.04
| ChannelStore.CreateDirectChannel | p99 | 378ms | 229ms | -149ms | -39.47
| ChannelStore.GetChannelUnread | p99 | 75ms | 48ms | -27ms | -36.00
| DraftStore.Delete | p99 | 73ms | 48ms | -25ms | -34.28
| JobStore.UpdateStatus | p99 | 52ms | 35ms | -17ms | -33.01
| EmojiStore.GetByName | p99 | 53ms | 36ms | -17ms | -32.34
| ChannelStore.GetAllChannelMembersNotifyPropsForChannel | p99 | 81ms | 59ms | -22ms | -27.17
| LinkMetadataStore.Save | p99 | 59ms | 44ms | -15ms | -25.27
| UserStore.UpdateFailedPasswordAttempts | p99 | 36ms | 27ms | -9ms | -25.15
| TeamStore.GetMember | p99 | 20ms | 15ms | -5ms | -24.94
| PostStore.GetPostIdAfterTime | p99 | 8ms | 6ms | -2ms | -24.22
| ThreadStore.MaintainMembership | p99 | 62ms | 48ms | -14ms | -22.45
| FileInfoStore.GetForPost | p99 | 32ms | 25ms | -7ms | -21.75
| ChannelStore.GetChannelsByUser | p99 | 37ms | 29ms | -8ms | -21.68
| JobStore.GetNewestJobByStatusesAndType | p99 | 42ms | 33ms | -9ms | -21.43
| PostStore.Update | p99 | 105ms | 83ms | -22ms | -20.98
| LinkMetadataStore.Get | p99 | 39ms | 31ms | -8ms | -20.69
| UserStore.UpdateUpdateAt | p99 | 10ms | 8ms | -2ms | -20.37
| ChannelStore.GetFileCount | p99 | 61ms | 49ms | -12ms | -19.55
| PostStore.GetSingle | p99 | 31ms | 25ms | -6ms | -19.27
| FileInfoStore.AttachToPost | p99 | 84ms | 68ms | -16ms | -19.15
| ChannelStore.GetSidebarCategory | p99 | 210ms | 174ms | -36ms | -17.14
| PostStore.GetPosts | p99 | 59ms | 49ms | -10ms | -17.06
| SystemStore.GetByName | p99 | 19ms | 16ms | -3ms | -16.17
| ReactionStore.GetForPost | p99 | 44ms | 37ms | -7ms | -16.03
| UserStore.GetAllProfilesInChannel | p99 | 483ms | 407ms | -76ms | -15.73
| ThreadStore.GetThreadFollowers | p99 | 27ms | 23ms | -4ms | -14.72
| ThreadStore.GetThreadForUser | p99 | 56ms | 48ms | -8ms | -14.25
| GroupStore.GetGroups | p99 | 44ms | 38ms | -6ms | -13.63
| ChannelStore.CreateInitialSidebarCategories | p99 | 429ms | 371ms | -58ms | -13.53
| ChannelStore.GetMany | p99 | 93ms | 81ms | -12ms | -12.86
| ChannelStore.UpdateSidebarChannelsByPreferences | p99 | 32ms | 28ms | -4ms | -12.65
| PreferenceStore.GetAll | p99 | 40ms | 35ms | -5ms | -12.52
| PostAcknowledgementStore.GetForPosts | p99 | 41ms | 36ms | -5ms | -12.27
| StatusStore.SaveOrUpdateMany | p99 | 207ms | 182ms | -25ms | -12.09
| SessionStore.UpdateLastActivityAt | p99 | 41ms | 36ms | -5ms | -12.07
| JobStore.GetAllByStatus | p99 | 87ms | 77ms | -10ms | -11.45
| ChannelStore.GetChannelsWithUnreadsAndWithMentions | p99 | 44ms | 39ms | -5ms | -11.26
| TeamStore.Get | p99 | 27ms | 24ms | -3ms | -11.03
| PostPriorityStore.GetForPosts | p99 | 47ms | 42ms | -5ms | -10.71
| ChannelStore.UpdateLastViewedAt | p99 | 39ms | 35ms | -4ms | -10.27
| PostStore.GetPostsByThread | p99 | 40ms | 36ms | -4ms | -10.07
| StatusStore.UpdateLastActivityAt | p99 | 41ms | 37ms | -4ms | -9.86
| StatusStore.SaveOrUpdate | p99 | 73ms | 66ms | -7ms | -9.63
| ChannelStore.GetPinnedPostCount | p99 | 42ms | 38ms | -4ms | -9.42
| AuditStore.Save | p99 | 34ms | 31ms | -3ms | -8.94
| ChannelStore.IncrementMentionCount | p99 | 48ms | 44ms | -4ms | -8.36
| FileInfoStore.Get | p99 | 60ms | 55ms | -5ms | -8.36
| UserStore.IsEmpty | p99 | 24ms | 22ms | -2ms | -8.23
| PostStore.GetVisiblePostIdAroundTime | p99 | 37ms | 34ms | -3ms | -8.18
| PreferenceStore.Get | p99 | 49ms | 45ms | -4ms | -8.17
| PostStore.GetEtag | p99 | 74ms | 68ms | -6ms | -8.07
| JobStore.UpdateOptimistically | p99 | 38ms | 35ms | -3ms | -7.97
| FileInfoStore.Save | p99 | 88ms | 81ms | -7ms | -7.97
| UserStore.GetForLogin | p99 | 39ms | 36ms | -3ms | -7.75
| UserStore.Get | p99 | 81ms | 75ms | -6ms | -7.36
| SessionStore.Save | p99 | 28ms | 26ms | -2ms | -7.17
| PostStore.Get | p99 | 114ms | 106ms | -8ms | -7.01
| StatusStore.Get | p99 | 43ms | 40ms | -3ms | -6.96
| ChannelStore.GetForPost | p99 | 87ms | 81ms | -6ms | -6.88
| ThreadStore.UpdateMembership | p99 | 30ms | 28ms | -2ms | -6.66
| ThreadStore.GetMembershipForUser | p99 | 46ms | 43ms | -3ms | -6.49
| PostStore.Save | p99 | 221ms | 207ms | -14ms | -6.34
| UserStore.GetProfileByIds | p99 | 145ms | 136ms | -9ms | -6.21
| SessionStore.GetSessionsWithActiveDeviceIds | p99 | 34ms | 32ms | -2ms | -5.94
| DraftStore.Upsert | p99 | 93ms | 88ms | -5ms | -5.37
| ChannelStore.GetBoardChannel | p99 | 69ms | 66ms | -3ms | -4.32
| ChannelStore.GetGuestCount | p99 | 46ms | 44ms | -2ms | -4.31
| WebhookStore.GetOutgoingByTeam | p99 | 71ms | 68ms | -3ms | -4.23
| ChannelStore.GetMembersForUserWithPagination | p99 | 48ms | 46ms | -2ms | -4.16
| GroupStore.GetByName | p99 | 49ms | 47ms | -2ms | -4.06
| PreferenceStore.Save | p99 | 140ms | 136ms | -4ms | -2.86
| UserStore.Save | p99 | 425ms | 415ms | -10ms | -2.35
### API times avg (worsened):
| | | Base | Actual | Delta | Delta % |
| --- | --- | --- | --- | --- | --- |
| searchPostsInAllTeams | avg | 785ms | 1.148s | 363ms | 46.23
| searchPostsInTeam | avg | 397ms | 571ms | 174ms | 43.80
| setPostReminder | avg | 30ms | 42ms | 12ms | 39.48
| getChannelsForUser | avg | 14ms | 17ms | 3ms | 21.09
| searchGroupChannels | avg | 10ms | 12ms | 2ms | 20.47
| getChannelMembers | avg | 21ms | 25ms | 4ms | 19.47
| createUser | avg | 156ms | 183ms | 27ms | 17.34
| getTeamStats | avg | 42ms | 49ms | 7ms | 16.56
| getCategoriesForTeamForUser | avg | 20ms | 23ms | 3ms | 14.87
| saveReaction | avg | 34ms | 39ms | 5ms | 14.65
| autocompleteChannelsForTeamForSearch | avg | 43ms | 49ms | 6ms | 13.90
| getPublicChannelsForTeam | avg | 46ms | 51ms | 5ms | 10.76
| createChannel | avg | 891ms | 976ms | 85ms | 9.54
| updateCategoriesForTeamForUser | avg | 89ms | 96ms | 7ms | 7.85
| login | avg | 130ms | 138ms | 8ms | 6.14
| getPostThread | avg | 37ms | 39ms | 2ms | 5.34
| searchAllChannels | avg | 419ms | 440ms | 21ms | 5.01
| createDirectChannel | avg | 1.465s | 1.534s | 69ms | 4.71
| addChannelMember | avg | 811ms | 822ms | 11ms | 1.36
### API times p99 (worsened):
| | | Base | Actual | Delta | Delta % |
| --- | --- | --- | --- | --- | --- |
| createUser | p99 | 476ms | 1.687s | 1.211s | 254.64
| getChannelMembers | p99 | 98ms | 240ms | 142ms | 144.90
| addTeamMember | p99 | 994ms | 2.045s | 1.051s | 105.74
| deletePost | p99 | 175ms | 340ms | 165ms | 94.29
| setPostReminder | p99 | 222ms | 405ms | 183ms | 82.34
| root | p99 | 19ms | 33ms | 14ms | 75.29
| unfollowThreadByUser | p99 | 204ms | 313ms | 109ms | 53.43
| getPublicChannelsForTeam | p99 | 182ms | 229ms | 47ms | 25.84
| searchUsers | p99 | 134ms | 156ms | 22ms | 16.42
| searchGroupChannels | p99 | 90ms | 98ms | 8ms | 8.87
| saveReaction | p99 | 224ms | 242ms | 18ms | 8.03
| getChannelsForTeamForUser | p99 | 87ms | 92ms | 5ms | 5.75
| getPostThread | p99 | 576ms | 609ms | 33ms | 5.73
| searchPostsInTeam | p99 | 8.911s | 9.361s | 450ms | 5.05
| viewChannel | p99 | 239ms | 249ms | 10ms | 4.19
| login | p99 | 442ms | 458ms | 16ms | 3.62
| getFilePreview | p99 | 211ms | 218ms | 7ms | 3.32
| deleteDraft | p99 | 93ms | 96ms | 3ms | 3.21
| updateCategoriesForTeamForUser | p99 | 468ms | 483ms | 15ms | 3.21
| updateReadStateThreadByUser | p99 | 370ms | 378ms | 8ms | 2.16
### API times avg (improved):
| | | Base | Actual | Delta | Delta % |
| --- | --- | --- | --- | --- | --- |
| getProfileImage | avg | 45ms | 16ms | -29ms | -65.01
| followThreadByUser | avg | 35ms | 16ms | -19ms | -54.61
| createSchedulePost | avg | 11ms | 7ms | -4ms | -36.48
| getChannelUnread | avg | 6ms | 4ms | -2ms | -35.16
| createCategoryForTeamForUser | avg | 38ms | 26ms | -12ms | -31.78
| logout | avg | 81ms | 70ms | -11ms | -13.53
| addTeamMember | avg | 579ms | 504ms | -75ms | -12.95
| getConfig | avg | 31ms | 28ms | -3ms | -9.81
| createPost | avg | 160ms | 147ms | -13ms | -8.15
| createGroupChannel | avg | 2.305s | 2.247s | -58ms | -2.52
| removeUserCustomStatus | avg | 802ms | 788ms | -14ms | -1.74
### API times p99 (improved):
| | | Base | Actual | Delta | Delta % |
| --- | --- | --- | --- | --- | --- |
| getUsersByIds | p99 | 14ms | 5ms | -9ms | -65.62
| getProfileImage | p99 | 249ms | 98ms | -151ms | -60.75
| getUserStatusesByIds | p99 | 22ms | 9ms | -13ms | -58.88
| followThreadByUser | p99 | 410ms | 194ms | -216ms | -52.68
| createSchedulePost | p99 | 157ms | 80ms | -77ms | -49.04
| patchPost | p99 | 340ms | 241ms | -99ms | -29.08
| createGroupChannel | p99 | 7s | 4.982s | -2.018s | -28.83
| getChannelUnread | p99 | 75ms | 54ms | -21ms | -28.00
| getConfig | p99 | 174ms | 135ms | -39ms | -22.39
| logout | p99 | 465ms | 370ms | -95ms | -20.43
| getChannel | p99 | 189ms | 158ms | -31ms | -16.37
| getPreferences | p99 | 41ms | 36ms | -5ms | -12.07
| upsertDraft | p99 | 107ms | 96ms | -11ms | -10.29
| getTeamScheduledPosts | p99 | 42ms | 38ms | -4ms | -9.51
| getChannelsForUser | p99 | 143ms | 133ms | -10ms | -7.00
| getPostsForChannelAroundLastUnread | p99 | 734ms | 683ms | -51ms | -6.94
| getChannelStats | p99 | 44ms | 41ms | -3ms | -6.89
| getChannelMembersForUser | p99 | 51ms | 48ms | -3ms | -5.89
| getClientConfig | p99 | 49ms | 47ms | -2ms | -4.11
| getTeamsUnreadForUser | p99 | 54ms | 52ms | -2ms | -3.67
| getFileThumbnail | p99 | 199ms | 192ms | -7ms | -3.52
| updatePreferences | p99 | 175ms | 169ms | -6ms | -3.43
| getChannelMember | p99 | 180ms | 174ms | -6ms | -3.33
| getDrafts | p99 | 87ms | 85ms | -2ms | -2.30
### Store times:
| | | Base | Actual | Delta | Delta % |
| --- | --- | --- | --- | --- | --- |
| AuditStore.Save |  Avg| 4ms| 4ms | 0s | 0.000
| |  P99| 34ms| 31ms | -3ms | -8.936
| BotStore.Get |  Avg| 3ms| 2ms | -1ms | -39.063
| |  P99| 23ms| 9ms | -14ms | -61.538
| ChannelMemberHistoryStore.LogJoinEvent |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 13ms| 14ms | 1ms | 7.647
| ChannelStore.Autocomplete |  Avg| 418ms| 440ms | 22ms | 5.259
| |  P99| 990ms| 994ms | 4ms | 0.404
| ChannelStore.AutocompleteInTeamForSearch |  Avg| 43ms| 48ms | 5ms | 11.702
| |  P99| 451ms| 454ms | 3ms | 0.665
| ChannelStore.CreateDirectChannel |  Avg| 33ms| 29ms | -4ms | -12.251
| |  P99| 378ms| 229ms | -149ms | -39.470
| ChannelStore.CreateInitialSidebarCategories |  Avg| 62ms| 63ms | 1ms | 1.619
| |  P99| 429ms| 371ms | -58ms | -13.528
| ChannelStore.CreateSidebarCategory |  Avg| 26ms| 21ms | -5ms | -19.322
| |  P99| 96ms| 97ms | 1ms | 1.042
| ChannelStore.Get |  Avg| 9ms| 11ms | 2ms | 21.867
| |  P99| 121ms| 171ms | 50ms | 41.315
| ChannelStore.GetAllChannelMembersForUser |  Avg| 7ms| 7ms | 0s | 0.000
| |  P99| 73ms| 72ms | -1ms | -1.364
| ChannelStore.GetAllChannelMembersNotifyPropsForChannel |  Avg| 13ms| 10ms | -3ms | -23.021
| |  P99| 81ms| 59ms | -22ms | -27.168
| ChannelStore.GetBoardChannel |  Avg| 4ms| 4ms | 0s | 0.000
| |  P99| 69ms| 66ms | -3ms | -4.320
| ChannelStore.GetByName |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 18ms| 35ms | 17ms | 95.148
| ChannelStore.GetChannelUnread |  Avg| 5ms| 4ms | -1ms | -19.702
| |  P99| 75ms| 48ms | -27ms | -36.000
| ChannelStore.GetChannels |  Avg| 7ms| 7ms | 0s | 0.000
| |  P99| 84ms| 87ms | 3ms | 3.580
| ChannelStore.GetChannelsByUser |  Avg| 4ms| 4ms | 0s | 0.000
| |  P99| 37ms| 29ms | -8ms | -21.679
| ChannelStore.GetChannelsWithUnreadsAndWithMentions |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 44ms| 39ms | -5ms | -11.264
| ChannelStore.GetFileCount |  Avg| 4ms| 4ms | 0s | 0.000
| |  P99| 61ms| 49ms | -12ms | -19.550
| ChannelStore.GetForPost |  Avg| 7ms| 7ms | 0s | 0.000
| |  P99| 87ms| 81ms | -6ms | -6.878
| ChannelStore.GetGuestCount |  Avg| 4ms| 4ms | 0s | 0.000
| |  P99| 46ms| 44ms | -2ms | -4.314
| ChannelStore.GetMany |  Avg| 10ms| 7ms | -3ms | -28.732
| |  P99| 93ms| 81ms | -12ms | -12.857
| ChannelStore.GetMember |  Avg| 8ms| 10ms | 2ms | 23.665
| |  P99| 92ms| 91ms | -1ms | -1.086
| ChannelStore.GetMemberCount |  Avg| 8ms| 7ms | -1ms | -13.029
| |  P99| 63ms| 63ms | 0s | 0.000
| ChannelStore.GetMemberForPost |  Avg| 25ms| 26ms | 1ms | 3.923
| |  P99| 100ms| 134ms | 34ms | 34.110
| ChannelStore.GetMemberLastViewedAt |  Avg| 4ms| 4ms | 0s | 0.000
| |  P99| 71ms| 74ms | 3ms | 4.206
| ChannelStore.GetMembers |  Avg| 9ms| 17ms | 8ms | 85.254
| |  P99| 49ms| 240ms | 191ms | 389.796
| ChannelStore.GetMembersForUser |  Avg| 6ms| 7ms | 1ms | 16.072
| |  P99| 75ms| 76ms | 1ms | 1.328
| ChannelStore.GetMembersForUserWithPagination |  Avg| 7ms| 7ms | 0s | 0.000
| |  P99| 48ms| 46ms | -2ms | -4.164
| ChannelStore.GetPinnedPostCount |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 42ms| 38ms | -4ms | -9.421
| ChannelStore.GetPublicChannelsForTeam |  Avg| 45ms| 50ms | 5ms | 11.152
| |  P99| 171ms| 226ms | 55ms | 32.256
| ChannelStore.GetSidebarCategoriesForTeamForUser |  Avg| 5ms| 5ms | 0s | 0.000
| |  P99| 31ms| 32ms | 1ms | 3.211
| ChannelStore.GetSidebarCategory |  Avg| 14ms| 12ms | -2ms | -14.082
| |  P99| 210ms| 174ms | -36ms | -17.143
| ChannelStore.GetTeamChannels |  Avg| 39ms| 58ms | 19ms | 48.482
| |  P99| 92ms| 234ms | 142ms | 154.349
| ChannelStore.IncrementMentionCount |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 48ms| 44ms | -4ms | -8.355
| ChannelStore.Save |  Avg| 14ms| 14ms | 0s | 0.000
| |  P99| 151ms| 172ms | 21ms | 13.908
| ChannelStore.SaveMember |  Avg| 23ms| 23ms | 0s | 0.000
| |  P99| 67ms| 83ms | 16ms | 24.040
| ChannelStore.SearchGroupChannels |  Avg| 9ms| 12ms | 3ms | 31.908
| |  P99| 90ms| 97ms | 7ms | 7.770
| ChannelStore.UpdateLastViewedAt |  Avg| 5ms| 5ms | 0s | 0.000
| |  P99| 39ms| 35ms | -4ms | -10.273
| ChannelStore.UpdateSidebarCategories |  Avg| 56ms| 68ms | 12ms | 21.613
| |  P99| 272ms| 448ms | 176ms | 64.594
| ChannelStore.UpdateSidebarChannelsByPreferences |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 32ms| 28ms | -4ms | -12.652
| ClusterDiscoveryStore.SetLastPingAt |  Avg| 6ms| 5ms | -1ms | -17.963
| |  P99| 71ms| 74ms | 3ms | 4.249
| CommandWebhookStore.Cleanup |  Avg| 31ms| 1ms | -30ms | -95.241
| |  P99| 244ms| 5ms | -239ms | -97.952
| DesktopTokensStore.DeleteOlderThan |  Avg| 2ms| 1ms | -1ms | -58.306
| |  P99| 5ms| 5ms | 0s | 0.000
| DraftStore.Delete |  Avg| 6ms| 5ms | -1ms | -17.822
| |  P99| 73ms| 48ms | -25ms | -34.284
| DraftStore.DeleteDraftsAssociatedWithPost |  Avg| 5ms| 9ms | 4ms | 73.686
| |  P99| 37ms| 154ms | 117ms | 312.021
| DraftStore.Get |  Avg| 6ms| 5ms | -1ms | -17.553
| |  P99| 91ms| 93ms | 2ms | 2.201
| DraftStore.GetDraftsForUser |  Avg| 6ms| 5ms | -1ms | -17.747
| |  P99| 83ms| 82ms | -1ms | -1.207
| DraftStore.Upsert |  Avg| 8ms| 7ms | -1ms | -12.949
| |  P99| 93ms| 88ms | -5ms | -5.369
| EmojiStore.GetByName |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 53ms| 36ms | -17ms | -32.344
| EmojiStore.GetMultipleByName |  Avg| 6ms| 9ms | 3ms | 49.354
| |  P99| 48ms| 96ms | 48ms | 99.482
| FileInfoStore.AttachToPost |  Avg| 8ms| 8ms | 0s | 0.000
| |  P99| 84ms| 68ms | -16ms | -19.147
| FileInfoStore.DeleteForPost |  Avg| 7ms| 0s | -7ms | -98.953
| |  P99| 10ms| 0s | -10ms | -100.432
| FileInfoStore.Get |  Avg| 4ms| 4ms | 0s | 0.000
| |  P99| 60ms| 55ms | -5ms | -8.355
| FileInfoStore.GetByIds |  Avg| 4ms| 4ms | 0s | 0.000
| |  P99| 48ms| 47ms | -1ms | -2.068
| FileInfoStore.GetForPost |  Avg| 3ms| 2ms | -1ms | -37.857
| |  P99| 32ms| 25ms | -7ms | -21.752
| FileInfoStore.GetWithOptions |  Avg| 6ms| 6ms | 0s | 0.000
| |  P99| 10ms| 10ms | 0s | 0.000
| FileInfoStore.Save |  Avg| 7ms| 6ms | -1ms | -13.431
| |  P99| 88ms| 81ms | -7ms | -7.973
| FileInfoStore.SetContent |  Avg| 10ms| 9ms | -1ms | -10.400
| |  P99| 77ms| 113ms | 36ms | 46.992
| GroupStore.AdminRoleGroupsForSyncableMember |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 7ms| 8ms | 1ms | 14.355
| GroupStore.GetByName |  Avg| 4ms| 4ms | 0s | 0.000
| |  P99| 49ms| 47ms | -2ms | -4.055
| GroupStore.GetGroups |  Avg| 4ms| 3ms | -1ms | -28.239
| |  P99| 44ms| 38ms | -6ms | -13.628
| JobStore.GetAllByStatus |  Avg| 5ms| 4ms | -1ms | -21.804
| |  P99| 87ms| 77ms | -10ms | -11.453
| JobStore.GetCountByStatusAndType |  Avg| 4ms| 3ms | -1ms | -25.164
| |  P99| 51ms| 70ms | 19ms | 37.255
| JobStore.GetNewestJobByStatusesAndType |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 42ms| 33ms | -9ms | -21.429
| JobStore.Save |  Avg| 4ms| 4ms | 0s | 0.000
| |  P99| 38ms| 45ms | 7ms | 18.482
| JobStore.UpdateOptimistically |  Avg| 4ms| 4ms | 0s | 0.000
| |  P99| 38ms| 35ms | -3ms | -7.973
| JobStore.UpdateStatus |  Avg| 5ms| 5ms | 0s | 0.000
| |  P99| 52ms| 35ms | -17ms | -33.010
| JobStore.UpdateStatusOptimistically |  Avg| 4ms| 5ms | 1ms | 26.015
| |  P99| 26ms| 49ms | 23ms | 89.320
| LinkMetadataStore.Get |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 39ms| 31ms | -8ms | -20.693
| LinkMetadataStore.Save |  Avg| 5ms| 5ms | 0s | 0.000
| |  P99| 59ms| 44ms | -15ms | -25.272
| PluginStore.List |  Avg| 4ms| 0s | -4ms | -89.043
| |  P99| 163ms| 0s | -163ms | -100.015
| PostAcknowledgementStore.GetForPost |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 23ms| 22ms | -1ms | -4.285
| PostAcknowledgementStore.GetForPosts |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 41ms| 36ms | -5ms | -12.273
| PostPersistentNotificationStore.DeleteExpired |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 76ms| 36ms | -40ms | -52.632
| PostPersistentNotificationStore.Get |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 38ms| 42ms | 4ms | 10.526
| PostPersistentNotificationStore.GetSingle |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 24ms| 24ms | 0s | 0.000
| PostPriorityStore.GetForPostWithContext |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 24ms| 23ms | -1ms | -4.151
| PostPriorityStore.GetForPosts |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 47ms| 42ms | -5ms | -10.706
| PostStore.AnalyticsPostCount |  Avg| 299ms| 402ms | 103ms | 34.405
| |  P99| 498ms| 985ms | 487ms | 97.889
| PostStore.Delete |  Avg| 15ms| 16ms | 1ms | 6.712
| |  P99| 75ms| 154ms | 79ms | 105.328
| PostStore.Get |  Avg| 8ms| 8ms | 0s | 0.000
| |  P99| 114ms| 106ms | -8ms | -7.011
| PostStore.GetEtag |  Avg| 5ms| 4ms | -1ms | -21.380
| |  P99| 74ms| 68ms | -6ms | -8.066
| PostStore.GetMaxPostSize |  Avg| 0s| 0s | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| PostStore.GetPostIdAfterTime |  Avg| 2ms| 1ms | -1ms | -64.767
| |  P99| 8ms| 6ms | -2ms | -24.219
| PostStore.GetPostReminderMetadata |  Avg| 10ms| 9ms | -1ms | -9.903
| |  P99| 145ms| 63ms | -82ms | -56.546
| PostStore.GetPostReminders |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 20ms | 15ms | 303.030
| PostStore.GetPosts |  Avg| 6ms| 6ms | 0s | 0.000
| |  P99| 59ms| 49ms | -10ms | -17.058
| PostStore.GetPostsAfter |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 12ms| 11ms | -1ms | -8.032
| PostStore.GetPostsBefore |  Avg| 6ms| 6ms | 0s | 0.000
| |  P99| 82ms| 83ms | 1ms | 1.217
| PostStore.GetPostsByThread |  Avg| 4ms| 4ms | 0s | 0.000
| |  P99| 40ms| 36ms | -4ms | -10.072
| PostStore.GetPostsSince |  Avg| 11ms| 12ms | 1ms | 9.157
| |  P99| 88ms| 93ms | 5ms | 5.664
| PostStore.GetSingle |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 31ms| 25ms | -6ms | -19.271
| PostStore.GetVisiblePostIdAroundTime |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 37ms| 34ms | -3ms | -8.182
| PostStore.InvalidateLastPostTimeCache |  Avg| 0s| 0s | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| PostStore.Save |  Avg| 20ms| 18ms | -2ms | -9.796
| |  P99| 221ms| 207ms | -14ms | -6.335
| PostStore.SearchPostsForUser |  Avg| 521ms| 749ms | 228ms | 43.789
| |  P99| 10s| 10s | 0s | 0.000
| PostStore.SetPostReminder |  Avg| 6ms| 9ms | 3ms | 49.640
| |  P99| 41ms| 48ms | 7ms | 17.177
| PostStore.Update |  Avg| 16ms| 15ms | -1ms | -6.115
| |  P99| 105ms| 83ms | -22ms | -20.978
| PreferenceStore.DeleteCategoryAndName |  Avg| 2ms| 6ms | 4ms | 206.183
| |  P99| 8ms| 154ms | 146ms | 1946.573
| PreferenceStore.Get |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 49ms| 45ms | -4ms | -8.171
| PreferenceStore.GetAll |  Avg| 4ms| 4ms | 0s | 0.000
| |  P99| 40ms| 35ms | -5ms | -12.518
| PreferenceStore.Save |  Avg| 10ms| 10ms | 0s | 0.000
| |  P99| 140ms| 136ms | -4ms | -2.859
| ProductNoticesStore.ClearOldNotices |  Avg| 6ms| 7ms | 1ms | 15.668
| |  P99| 10ms| 10ms | 0s | 0.000
| PropertyFieldStore.GetForGroup |  Avg| 187ms| 74ms | -113ms | -60.403
| |  P99| 496ms| 241ms | -255ms | -51.451
| PropertyFieldStore.SearchPropertyFields |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 11ms| 13ms | 2ms | 18.559
| PropertyGroupStore.Get |  Avg| 2ms| 3ms | 1ms | 58.021
| |  P99| 9ms| 23ms | 14ms | 153.852
| PropertyValueStore.SearchPropertyValues |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 12ms| 14ms | 2ms | 16.838
| ReactionStore.GetForPost |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 44ms| 37ms | -7ms | -16.029
| RoleStore.ChannelHigherScopedPermissions |  Avg| 5ms| 13ms | 8ms | 161.038
| |  P99| 24ms| 88ms | 64ms | 265.906
| RoleStore.GetByNames |  Avg| 7ms| 30ms | 23ms | 323.395
| |  P99| 85ms| 97ms | 12ms | 14.201
| ScheduledPostStore.CreateScheduledPost |  Avg| 10ms| 7ms | -3ms | -29.944
| |  P99| 157ms| 80ms | -77ms | -49.040
| ScheduledPostStore.GetMaxMessageSize |  Avg| 0s| 0s | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| ScheduledPostStore.GetPendingScheduledPosts |  Avg| 5ms| 4ms | -1ms | -21.473
| |  P99| 43ms| 82ms | 39ms | 91.228
| ScheduledPostStore.GetScheduledPostsForUser |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 22ms| 21ms | -1ms | -4.453
| ScheduledPostStore.UpdateOldScheduledPosts |  Avg| 2ms| 1ms | -1ms | -57.334
| |  P99| 10ms| 20ms | 10ms | 105.079
| SessionStore.Get |  Avg| 4ms| 5ms | 1ms | 22.764
| |  P99| 49ms| 58ms | 9ms | 18.325
| SessionStore.GetLRUSessions |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 20ms| 20ms | 0s | 0.000
| SessionStore.GetSessionsExpired |  Avg| 3ms| 5ms | 2ms | 74.219
| |  P99| 10ms| 47ms | 37ms | 381.443
| SessionStore.GetSessionsWithActiveDeviceIds |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 34ms| 32ms | -2ms | -5.942
| SessionStore.Remove |  Avg| 4ms| 4ms | 0s | 0.000
| |  P99| 22ms| 23ms | 1ms | 4.577
| SessionStore.Save |  Avg| 6ms| 6ms | 0s | 0.000
| |  P99| 28ms| 26ms | -2ms | -7.173
| SessionStore.UpdateLastActivityAt |  Avg| 5ms| 5ms | 0s | 0.000
| |  P99| 41ms| 36ms | -5ms | -12.066
| StatusStore.Get |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 43ms| 40ms | -3ms | -6.956
| StatusStore.GetByIds |  Avg| 6ms| 5ms | -1ms | -16.955
| |  P99| 91ms| 92ms | 1ms | 1.104
| StatusStore.SaveOrUpdate |  Avg| 6ms| 5ms | -1ms | -18.109
| |  P99| 73ms| 66ms | -7ms | -9.631
| StatusStore.SaveOrUpdateMany |  Avg| 14ms| 11ms | -3ms | -21.411
| |  P99| 207ms| 182ms | -25ms | -12.088
| StatusStore.UpdateExpiredDNDStatuses |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 21ms| 30ms | 9ms | 42.254
| StatusStore.UpdateLastActivityAt |  Avg| 4ms| 4ms | 0s | 0.000
| |  P99| 41ms| 37ms | -4ms | -9.862
| SystemStore.GetByName |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 19ms| 16ms | -3ms | -16.165
| TeamStore.Get |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 27ms| 24ms | -3ms | -11.032
| TeamStore.GetActiveMemberCount |  Avg| 40ms| 48ms | 8ms | 20.121
| |  P99| 98ms| 99ms | 1ms | 1.020
| TeamStore.GetAllPage |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 22ms| 21ms | -1ms | -4.591
| TeamStore.GetChannelUnreadsForAllTeams |  Avg| 4ms| 5ms | 1ms | 23.921
| |  P99| 38ms| 38ms | 0s | 0.000
| TeamStore.GetMember |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 20ms| 15ms | -5ms | -24.935
| TeamStore.GetTeamsByUserId |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 21ms| 21ms | 0s | 0.000
| TeamStore.GetTeamsForUser |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 21ms| 20ms | -1ms | -4.771
| TeamStore.GetTotalMemberCount |  Avg| 30ms| 39ms | 9ms | 29.950
| |  P99| 50ms| 98ms | 48ms | 96.594
| TeamStore.SaveMember |  Avg| 19ms| 19ms | 0s | 0.000
| |  P99| 28ms| 31ms | 3ms | 10.635
| TemporaryPostStore.GetExpiredPosts |  Avg| 1ms| 10ms | 9ms | 615.649
| |  P99| 5ms| 229ms | 224ms | 4525.253
| ThreadStore.Get |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 47ms| 56ms | 9ms | 19.049
| ThreadStore.GetMembershipForUser |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 46ms| 43ms | -3ms | -6.491
| ThreadStore.GetTeamsUnreadForUser |  Avg| 4ms| 4ms | 0s | 0.000
| |  P99| 38ms| 37ms | -1ms | -2.635
| ThreadStore.GetThreadFollowers |  Avg| 3ms| 2ms | -1ms | -39.910
| |  P99| 27ms| 23ms | -4ms | -14.719
| ThreadStore.GetThreadForUser |  Avg| 6ms| 6ms | 0s | 0.000
| |  P99| 56ms| 48ms | -8ms | -14.246
| ThreadStore.GetThreadUnreadReplyCount |  Avg| 5ms| 5ms | 0s | 0.000
| |  P99| 49ms| 48ms | -1ms | -2.033
| ThreadStore.GetThreadsForUser |  Avg| 7ms| 7ms | 0s | 0.000
| |  P99| 87ms| 88ms | 1ms | 1.145
| ThreadStore.GetTotalThreads |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 24ms| 23ms | -1ms | -4.164
| ThreadStore.GetTotalUnreadMentions |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 26ms| 25ms | -1ms | -3.830
| ThreadStore.GetTotalUnreadThreads |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 24ms| 23ms | -1ms | -4.161
| ThreadStore.GetTotalUnreadUrgentMentions |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 24ms| 23ms | -1ms | -4.188
| ThreadStore.MaintainMembership |  Avg| 7ms| 6ms | -1ms | -14.698
| |  P99| 62ms| 48ms | -14ms | -22.449
| ThreadStore.MarkAllAsReadByChannels |  Avg| 4ms| 3ms | -1ms | -25.097
| |  P99| 24ms| 25ms | 1ms | 4.089
| ThreadStore.MarkAllAsReadByTeam |  Avg| 8ms| 8ms | 0s | 0.000
| |  P99| 24ms| 24ms | 0s | 0.000
| ThreadStore.MarkAsRead |  Avg| 4ms| 4ms | 0s | 0.000
| |  P99| 29ms| 28ms | -1ms | -3.414
| ThreadStore.UpdateMembership |  Avg| 4ms| 4ms | 0s | 0.000
| |  P99| 30ms| 28ms | -2ms | -6.661
| TokenStore.Cleanup |  Avg| 27ms| 1ms | -26ms | -95.311
| |  P99| 244ms| 5ms | -239ms | -97.952
| UserAccessTokenStore.GetByToken |  Avg| 4ms| 4ms | 0s | 0.000
| |  P99| 40ms| 44ms | 4ms | 10.126
| UserAccessTokenStore.GetExpiredBefore |  Avg| 4ms| 2ms | -2ms | -44.892
| |  P99| 5ms| 5ms | 0s | 0.000
| UserAccessTokenStore.GetExpiringTokens |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 5ms| 5ms | 0s | 0.000
| UserStore.AutocompleteUsersInChannel |  Avg| 36ms| 35ms | -1ms | -2.790
| |  P99| 202ms| 200ms | -2ms | -0.990
| UserStore.Count |  Avg| 13ms| 14ms | 1ms | 7.949
| |  P99| 81ms| 90ms | 9ms | 11.075
| UserStore.Get |  Avg| 5ms| 5ms | 0s | 0.000
| |  P99| 81ms| 75ms | -6ms | -7.364
| UserStore.GetAllProfiles |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 23ms| 23ms | 0s | 0.000
| UserStore.GetAllProfilesInChannel |  Avg| 80ms| 53ms | -27ms | -33.957
| |  P99| 483ms| 407ms | -76ms | -15.732
| UserStore.GetByUsername |  Avg| 3ms| 4ms | 1ms | 28.718
| |  P99| 49ms| 85ms | 36ms | 72.733
| UserStore.GetForLogin |  Avg| 3ms| 3ms | 0s | 0.000
| |  P99| 39ms| 36ms | -3ms | -7.751
| UserStore.GetMany |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 20ms| 8ms | -12ms | -59.403
| UserStore.GetProfileByIds |  Avg| 7ms| 6ms | -1ms | -13.835
| |  P99| 145ms| 136ms | -9ms | -6.213
| UserStore.GetProfilesByUsernames |  Avg| 4ms| 4ms | 0s | 0.000
| |  P99| 70ms| 70ms | 0s | 0.000
| UserStore.GetProfilesInChannel |  Avg| 95ms| 95ms | 0s | 0.000
| |  P99| 233ms| 236ms | 3ms | 1.288
| UserStore.GetProfilesNotInChannel |  Avg| 12ms| 8ms | -4ms | -34.117
| |  P99| 92ms| 24ms | -68ms | -73.911
| UserStore.GetUnreadCount |  Avg| 4ms| 4ms | 0s | 0.000
| |  P99| 36ms| 38ms | 2ms | 5.535
| UserStore.IsEmpty |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 24ms| 22ms | -2ms | -8.226
| UserStore.Save |  Avg| 137ms| 138ms | 1ms | 0.729
| |  P99| 425ms| 415ms | -10ms | -2.355
| UserStore.Search |  Avg| 23ms| 24ms | 1ms | 4.351
| |  P99| 117ms| 145ms | 28ms | 23.861
| UserStore.TryIncrementFailedPasswordAttempts |  Avg| 4ms| 4ms | 0s | 0.000
| |  P99| 24ms| 23ms | -1ms | -4.152
| UserStore.Update |  Avg| 10ms| 10ms | 0s | 0.000
| |  P99| 119ms| 121ms | 2ms | 1.684
| UserStore.UpdateFailedPasswordAttempts |  Avg| 4ms| 4ms | 0s | 0.000
| |  P99| 36ms| 27ms | -9ms | -25.148
| UserStore.UpdateLastLogin |  Avg| 5ms| 4ms | -1ms | -20.740
| |  P99| 21ms| 20ms | -1ms | -4.789
| UserStore.UpdateUpdateAt |  Avg| 5ms| 4ms | -1ms | -22.177
| |  P99| 10ms| 8ms | -2ms | -20.372
| UserTermsOfServiceStore.GetByUser |  Avg| 2ms| 2ms | 0s | 0.000
| |  P99| 22ms| 21ms | -1ms | -4.537
| WebhookStore.GetOutgoingByTeam |  Avg| 6ms| 6ms | 0s | 0.000
| |  P99| 71ms| 68ms | -3ms | -4.225
### API times:
| | | Base | Actual | Delta | Delta % |
| --- | --- | --- | --- | --- | --- |
| addChannelMember | Avg| 811ms| 822ms | 11ms | 1.356
| | P99| 2.467s| 2.46s | -7ms | -0.284
| addTeamMember | Avg| 579ms| 504ms | -75ms | -12.954
| | P99| 994ms| 2.045s | 1.051s | 105.741
| autocompleteChannelsForTeamForSearch | Avg| 43ms| 49ms | 6ms | 13.902
| | P99| 455ms| 454ms | -1ms | -0.220
| autocompleteUsers | Avg| 33ms| 34ms | 1ms | 2.986
| | P99| 201ms| 200ms | -1ms | -0.499
| createCategoryForTeamForUser | Avg| 38ms| 26ms | -12ms | -31.776
| | P99| 98ms| 97ms | -1ms | -1.020
| createChannel | Avg| 891ms| 976ms | 85ms | 9.539
| | P99| 2.452s| 2.47s | 18ms | 0.734
| createDirectChannel | Avg| 1.465s| 1.534s | 69ms | 4.710
| | P99| 4.762s| 4.761s | -1ms | -0.021
| createEmoji | Avg| 5ms| 6ms | 1ms | 19.914
| | P99| 10ms| 10ms | 0s | 0.000
| createGroupChannel | Avg| 2.305s| 2.247s | -58ms | -2.516
| | P99| 7s| 4.982s | -2.018s | -28.828
| createPost | Avg| 160ms| 147ms | -13ms | -8.146
| | P99| 908ms| 909ms | 1ms | 0.110
| createSchedulePost | Avg| 11ms| 7ms | -4ms | -36.479
| | P99| 157ms| 80ms | -77ms | -49.040
| createUser | Avg| 156ms| 183ms | 27ms | 17.336
| | P99| 476ms| 1.687s | 1.211s | 254.636
| deleteDraft | Avg| 6ms| 6ms | 0s | 0.000
| | P99| 93ms| 96ms | 3ms | 3.210
| deletePost | Avg| 25ms| 26ms | 1ms | 4.040
| | P99| 175ms| 340ms | 165ms | 94.294
| followThreadByUser | Avg| 35ms| 16ms | -19ms | -54.613
| | P99| 410ms| 194ms | -216ms | -52.682
| getAllTeams | Avg| 3ms| 3ms | 0s | 0.000
| | P99| 24ms| 24ms | 0s | 0.000
| getCategoriesForTeamForUser | Avg| 20ms| 23ms | 3ms | 14.870
| | P99| 230ms| 229ms | -1ms | -0.434
| getChannel | Avg| 12ms| 12ms | 0s | 0.000
| | P99| 189ms| 158ms | -31ms | -16.373
| getChannelMember | Avg| 13ms| 13ms | 0s | 0.000
| | P99| 180ms| 174ms | -6ms | -3.328
| getChannelMembers | Avg| 21ms| 25ms | 4ms | 19.468
| | P99| 98ms| 240ms | 142ms | 144.898
| getChannelMembersForTeamForUser | Avg| 7ms| 8ms | 1ms | 13.456
| | P99| 80ms| 80ms | 0s | 0.000
| getChannelMembersForUser | Avg| 8ms| 8ms | 0s | 0.000
| | P99| 51ms| 48ms | -3ms | -5.889
| getChannelStats | Avg| 3ms| 3ms | 0s | 0.000
| | P99| 44ms| 41ms | -3ms | -6.895
| getChannelUnread | Avg| 6ms| 4ms | -2ms | -35.156
| | P99| 75ms| 54ms | -21ms | -28.000
| getChannelsForTeamForUser | Avg| 8ms| 9ms | 1ms | 12.724
| | P99| 87ms| 92ms | 5ms | 5.748
| getChannelsForUser | Avg| 14ms| 17ms | 3ms | 21.094
| | P99| 143ms| 133ms | -10ms | -7.002
| getClientConfig | Avg| 5ms| 5ms | 0s | 0.000
| | P99| 49ms| 47ms | -2ms | -4.114
| getConfig | Avg| 31ms| 28ms | -3ms | -9.812
| | P99| 174ms| 135ms | -39ms | -22.395
| getDrafts | Avg| 6ms| 6ms | 0s | 0.000
| | P99| 87ms| 85ms | -2ms | -2.301
| getFilePreview | Avg| 48ms| 47ms | -1ms | -2.094
| | P99| 211ms| 218ms | 7ms | 3.316
| getFileThumbnail | Avg| 46ms| 45ms | -1ms | -2.181
| | P99| 199ms| 192ms | -7ms | -3.517
| getPostThread | Avg| 37ms| 39ms | 2ms | 5.339
| | P99| 576ms| 609ms | 33ms | 5.733
| getPostsForChannel | Avg| 36ms| 35ms | -1ms | -2.780
| | P99| 413ms| 409ms | -4ms | -0.969
| getPostsForChannelAroundLastUnread | Avg| 51ms| 50ms | -1ms | -1.964
| | P99| 734ms| 683ms | -51ms | -6.944
| getPreferences | Avg| 4ms| 4ms | 0s | 0.000
| | P99| 41ms| 36ms | -5ms | -12.067
| getProfileImage | Avg| 45ms| 16ms | -29ms | -65.010
| | P99| 249ms| 98ms | -151ms | -60.749
| getPublicChannelsForTeam | Avg| 46ms| 51ms | 5ms | 10.765
| | P99| 182ms| 229ms | 47ms | 25.844
| getTeamMember | Avg| 5ms| 4ms | -1ms | -19.871
| | P99| 82ms| 81ms | -1ms | -1.226
| getTeamMembersForUser | Avg| 3ms| 2ms | -1ms | -37.043
| | P99| 23ms| 22ms | -1ms | -4.325
| getTeamScheduledPosts | Avg| 5ms| 4ms | -1ms | -22.044
| | P99| 42ms| 38ms | -4ms | -9.508
| getTeamStats | Avg| 42ms| 49ms | 7ms | 16.557
| | P99| 98ms| 99ms | 1ms | 1.016
| getTeamsForUser | Avg| 3ms| 2ms | -1ms | -37.168
| | P99| 22ms| 21ms | -1ms | -4.569
| getTeamsUnreadForUser | Avg| 7ms| 7ms | 0s | 0.000
| | P99| 54ms| 52ms | -2ms | -3.674
| getThreadsForUser | Avg| 7ms| 7ms | 0s | 0.000
| | P99| 83ms| 83ms | 0s | 0.000
| getUser | Avg| 3ms| 3ms | 0s | 0.000
| | P99| 43ms| 44ms | 1ms | 2.318
| getUserStatus | Avg| 0s| 0s | 0s | 0.000
| | P99| 5ms| 5ms | 0s | 0.000
| getUserStatusesByIds | Avg| 1ms| 1ms | 0s | 0.000
| | P99| 22ms| 9ms | -13ms | -58.876
| getUsers | Avg| 12ms| 11ms | -1ms | -8.423
| | P99| 159ms| 159ms | 0s | 0.000
| getUsersByIds | Avg| 1ms| 1ms | 0s | 0.000
| | P99| 14ms| 5ms | -9ms | -65.618
| getUsersByNames | Avg| 5ms| 5ms | 0s | 0.000
| | P99| 73ms| 72ms | -1ms | -1.365
| getWebappPlugins | Avg| 0s| 0s | 0s | 0.000
| | P99| 5ms| 5ms | 0s | 0.000
| login | Avg| 130ms| 138ms | 8ms | 6.136
| | P99| 442ms| 458ms | 16ms | 3.616
| logout | Avg| 81ms| 70ms | -11ms | -13.526
| | P99| 465ms| 370ms | -95ms | -20.430
| patchPost | Avg| 35ms| 34ms | -1ms | -2.876
| | P99| 340ms| 241ms | -99ms | -29.083
| removeUserCustomStatus | Avg| 802ms| 788ms | -14ms | -1.745
| | P99| 2.455s| 2.454s | -1ms | -0.041
| root | Avg| 2ms| 2ms | 0s | 0.000
| | P99| 19ms| 33ms | 14ms | 75.290
| saveReaction | Avg| 34ms| 39ms | 5ms | 14.650
| | P99| 224ms| 242ms | 18ms | 8.030
| searchAllChannels | Avg| 419ms| 440ms | 21ms | 5.013
| | P99| 990ms| 994ms | 4ms | 0.404
| searchGroupChannels | Avg| 10ms| 12ms | 2ms | 20.471
| | P99| 90ms| 98ms | 8ms | 8.867
| searchPostsInAllTeams | Avg| 785ms| 1.148s | 363ms | 46.229
| | P99| 10s| 10s | 0s | 0.000
| searchPostsInTeam | Avg| 397ms| 571ms | 174ms | 43.800
| | P99| 8.911s| 9.361s | 450ms | 5.050
| searchUsers | Avg| 25ms| 25ms | 0s | 0.000
| | P99| 134ms| 156ms | 22ms | 16.422
| setPostReminder | Avg| 30ms| 42ms | 12ms | 39.482
| | P99| 222ms| 405ms | 183ms | 82.339
| submitPerformanceReport | Avg| 0s| 0s | 0s | 0.000
| | P99| 5ms| 5ms | 0s | 0.000
| unfollowThreadByUser | Avg| 21ms| 22ms | 1ms | 4.713
| | P99| 204ms| 313ms | 109ms | 53.431
| updateCategoriesForTeamForUser | Avg| 89ms| 96ms | 7ms | 7.849
| | P99| 468ms| 483ms | 15ms | 3.209
| updatePreferences | Avg| 13ms| 12ms | -1ms | -7.795
| | P99| 175ms| 169ms | -6ms | -3.431
| updateReadStateAllThreadsByUser | Avg| 8ms| 8ms | 0s | 0.000
| | P99| 24ms| 24ms | 0s | 0.000
| updateReadStateThreadByUser | Avg| 43ms| 43ms | 0s | 0.000
| | P99| 370ms| 378ms | 8ms | 2.161
| updateUserCustomStatus | Avg| 0s| 0s | 0s | 0.000
| | P99| 5ms| 5ms | 0s | 0.000
| uploadFileStream | Avg| 442ms| 441ms | -1ms | -0.226
| | P99| 992ms| 995ms | 3ms | 0.302
| upsertDraft | Avg| 9ms| 8ms | -1ms | -10.800
| | P99| 107ms| 96ms | -11ms | -10.290
| viewChannel | Avg| 21ms| 22ms | 1ms | 4.809
| | P99| 239ms| 249ms | 10ms | 4.188
