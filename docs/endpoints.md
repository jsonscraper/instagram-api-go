# Instagram API endpoint reference

99 unique GET routes. Configure `license_key` on the client. Query parameters below use the same names as the API; check Postman for required/optional rules.

New integrations can use `/gql/topsearch` for mixed search, `/gql/hashtag/medias` for hashtag results ranked by relevance, and `/v2/location/search` for places. Existing method names are kept. Start fresh when migrating a retired cursor. Use `ig.next_page_id` for pagination on `/gql/hashtag/medias` and the v2 hashtag routes. The hashtag recent routes now use relevance ranking. The GraphQL comment aliases return the current v2 comment shapes, with upstream ordering.

| SDK method | GET path | Query parameters | Purpose |
| --- | --- | --- | --- |
| `V1UserById` | `/v1/user/by/id` | `id`, `cache_timeout` | Get user info by ID |
| `V1UserByUsername` | `/v1/user/by/username` | `username`, `cache_timeout` | Get user info by username (by ID is faster) |
| `V1UserByUrl` | `/v1/user/by/url` | `url`, `cache_timeout` | Get user info by URL (by ID is faster) |
| `V1UserAbout` | `/v1/user/about` | `id`, `cache_timeout` | Get info about user by ID |
| `V1UserMediasChunk` | `/v1/user/medias/chunk` | `user_id`, `end_cursor`, `cache_timeout` | Get posts (chunked) |
| `V1UserMediasPinned` | `/v1/user/medias/pinned` | `user_id`, `amount`, `cache_timeout` | Get pinned posts |
| `V1UserClipsChunk` | `/v1/user/clips/chunk` | `user_id`, `end_cursor`, `cache_timeout` | Get reels (chunked) |
| `V1UserTagMediasChunk` | `/v1/user/tag/medias/chunk` | `user_id`, `max_id`, `cache_timeout` | Get tagged (mentions) posts |
| `V1UserStories` | `/v1/user/stories` | `user_id`, `amount`, `force`, `cache_timeout` | Get user stories by ID |
| `V1UserStoriesByUsername` | `/v1/user/stories/by/username` | `username`, `amount`, `force`, `cache_timeout` | Get user stories by username (by ID is faster) |
| `V1UserHighlights` | `/v1/user/highlights` | `user_id`, `amount`, `force`, `cache_timeout` | Get user highlights by ID |
| `V1UserHighlightsByUsername` | `/v1/user/highlights/by/username` | `username`, `amount`, `force`, `cache_timeout` | Get user highlights by username (by ID is faster) |
| `V1UserSearchFollowers` | `/v1/user/search/followers` | `user_id`, `query`, `force`, `cache_timeout` | Search in followers list by query (not working for legacy verified accounts) |
| `V1UserSearchFollowing` | `/v1/user/search/following` | `user_id`, `query`, `force`, `cache_timeout` | Search in followings list by query (not working for legacy verified accounts) |
| `V1UserFollowingChunk` | `/v1/user/following/chunk` | `user_id`, `max_id`, `cache_timeout` | Get user following (chunked) |
| `V1UserFollowersChunk` | `/v1/user/followers/chunk` | `user_id`, `max_id`, `cache_timeout` | Get user followers (chunked) |
| `V1MediaById` | `/v1/media/by/id` | `id`, `cache_timeout` | Get media info by ID |
| `V1MediaByCode` | `/v1/media/by/code` | `code`, `cache_timeout` | Get media info by shortcode |
| `V1MediaByUrl` | `/v1/media/by/url` | `url`, `cache_timeout` | Get media info by URL |
| `V1MediaInsight` | `/v1/media/insight` | `media_id`, `cache_timeout` | Get media insights |
| `V1MediaCommentsChunk` | `/v1/media/comments/chunk` | `id`, `min_id`, `max_id`, `can_support_threading`, `cache_timeout` | Get media comments (chunked) |
| `V1MediaLikers` | `/v1/media/likers` | `id`, `cache_timeout` | Get media likers |
| `V1MediaUser` | `/v1/media/user` | `media_id`, `cache_timeout` | Get author of the media |
| `V1MediaOembed` | `/v1/media/oembed` | `url`, `cache_timeout` | Get media oEmbed data |
| `V1MediaCodeFromPk` | `/v1/media/code/from/pk` | `pk`, `cache_timeout` | Get media code from media ID (PK) (unlimited usage) |
| `V1MediaPkFromCode` | `/v1/media/pk/from/code` | `code`, `cache_timeout` | Get media ID (PK) from shortcode (unlimited usage) |
| `V1MediaPkFromUrl` | `/v1/media/pk/from/url` | `url`, `cache_timeout` | Get media ID (PK) from URL (unlimited usage) |
| `V1StoryById` | `/v1/story/by/id` | `id`, `cache_timeout` | Get story by ID |
| `V1StoryByUrl` | `/v1/story/by/url` | `url`, `cache_timeout` | Get story by URL |
| `V1StoryDownload` | `/v1/story/download` | `id` | Download story by ID |
| `V1StoryDownloadByUrl` | `/v1/story/download/by/url` | `url` | Download story by direct media URL (unlimited usage) |
| `V1StoryDownloadByStoryUrl` | `/v1/story/download/by/story/url` | `url` | Download story file by story URL (IG story link) |
| `V1HighlightById` | `/v1/highlight/by/id` | `id`, `cache_timeout` | Get highlight by ID |
| `V1HighlightByUrl` | `/v1/highlight/by/url` | `url`, `cache_timeout` | Get highlight by URL |
| `V1LocationById` | `/v1/location/by/id` | `id`, `cache_timeout` | Get location by ID |
| `V1LocationMediasTop` | `/v1/location/medias/top` | `location_pk`, `amount`, `cache_timeout` | Get location top medias |
| `V1LocationMediasRecent` | `/v1/location/medias/recent` | `location_pk`, `amount`, `cache_timeout` | Get location recent medias |
| `V1LocationMediasTopChunk` | `/v1/location/medias/top/chunk` | `location_pk`, `max_id`, `cache_timeout` | Get location top medias (chunked) |
| `V1LocationMediasRecentChunk` | `/v1/location/medias/recent/chunk` | `location_pk`, `max_id`, `cache_timeout` | Get location recent medias (chunked) |
| `V1LocationSearch` | `/v1/location/search` | `lat`, `lng`, `cache_timeout` | Search locations |
| `V1HashtagByName` | `/v1/hashtag/by/name` | `name`, `cache_timeout` | Get hashtag by name |
| `V1HashtagMediasTop` | `/v1/hashtag/medias/top` | `name`, `amount`, `cache_timeout` | Find Instagram posts and Reels ranked by hashtag relevance (compatibility route for /gql/hashtag/medias) |
| `V1HashtagMediasTopChunk` | `/v1/hashtag/medias/top/chunk` | `name`, `max_id`, `cache_timeout` | Find Instagram posts and Reels ranked by hashtag relevance (compatibility route for /gql/hashtag/medias) |
| `V1HashtagMediasTopRecentChunk` | `/v1/hashtag/medias/top/recent/chunk` | `name`, `max_id`, `cache_timeout` | Find Instagram posts and Reels ranked by hashtag relevance (compatibility route for /gql/hashtag/medias) |
| `V1HashtagMediasClipsChunk` | `/v1/hashtag/medias/clips/chunk` | `name`, `max_id`, `cache_timeout` | Find Instagram posts and Reels ranked by hashtag relevance (compatibility route for /gql/hashtag/medias) |
| `V1SearchHashtags` | `/v1/search/hashtags` | `query`, `cache_timeout` | Search hashtags |
| `V1SearchUsers` | `/v1/search/users` | `query`, `cache_timeout` | Search users |
| `V1SearchMusic` | `/v1/search/music` | `query`, `cache_timeout` | Search music |
| `V1FbsearchPlaces` | `/v1/fbsearch/places` | `query`, `lat`, `lng`, `cache_timeout` | Search Instagram places by name (compatibility route for /v2/location/search) |
| `V1FbsearchTopsearch` | `/v1/fbsearch/topsearch` | `query`, `cache_timeout` | Search Instagram top results (compatibility route for /gql/topsearch) |
| `V2UserById` | `/v2/user/by/id` | `id`, `cache_timeout` | Get user info by ID |
| `V2UserByUsername` | `/v2/user/by/username` | `username`, `cache_timeout` | Get user info by username |
| `V2UserstreamById` | `/v2/userstream/by/id` | `id`, `cache_timeout` | Get user info stream by ID |
| `V2UserstreamByUsername` | `/v2/userstream/by/username` | `username`, `cache_timeout` | Get user info stream by username |
| `V2UserStories` | `/v2/user/stories` | `user_id`, `force`, `safe_int`, `cache_timeout` | Get user stories by ID |
| `V2UserStoriesByUsername` | `/v2/user/stories/by/username` | `username`, `force`, `safe_int`, `cache_timeout` | Get user stories by username |
| `V2UserClips` | `/v2/user/clips` | `user_id`, `page_id`, `safe_int`, `cache_timeout` | Get user reels by ID |
| `V2UserFollowing` | `/v2/user/following` | `user_id`, `page_id`, `cache_timeout` | Get user following list |
| `V2UserFollowers` | `/v2/user/followers` | `user_id`, `page_id`, `cache_timeout` | Get one page of Instagram followers |
| `V2UserTagMedias` | `/v2/user/tag/medias` | `user_id`, `page_id`, `cache_timeout` | Get media where user is tagged |
| `V2UserHighlights` | `/v2/user/highlights` | `user_id`, `amount`, `force`, `cache_timeout` | Get user highlights by ID |
| `V2UserHighlightsByUsername` | `/v2/user/highlights/by/username` | `username`, `amount`, `force`, `cache_timeout` | Get user highlights by username (by ID is faster) |
| `V2UserExploreBusinessesById` | `/v2/user/explore/businesses/by/id` | `user_id`, `cache_timeout` | Get business suggestions for user |
| `V2UserSuggestedProfiles` | `/v2/user/suggested/profiles` | `user_id`, `expand_suggestion`, `cache_timeout` | Get suggested profiles for user |
| `V2MediaInfoById` | `/v2/media/info/by/id` | `id`, `cache_timeout` | Get media info by ID |
| `V2MediaInfoByCode` | `/v2/media/info/by/code` | `code`, `cache_timeout` | Get media info by shortcode |
| `V2MediaInfoByUrl` | `/v2/media/info/by/url` | `url`, `cache_timeout` | Get media info by URL |
| `V2MediaComments` | `/v2/media/comments` | `id`, `page_id`, `can_support_threading`, `cache_timeout` | Get media comments |
| `V2MediaLikers` | `/v2/media/likers` | `id`, `cache_timeout` | Get media likers |
| `V2MediaCommentOffensive` | `/v2/media/comment/offensive` | `media_id`, `comment`, `cache_timeout` | Check comment for offensiveness |
| `V2MediaCommentsReplies` | `/v2/media/comments/replies` | `media_id`, `comment_id`, `min_id`, `cache_timeout` | Get comment replies |
| `V2StoryById` | `/v2/story/by/id` | `id`, `cache_timeout` | Get story by ID |
| `V2TrackByCanonicalId` | `/v2/track/by/canonical/id` | `canonical_id`, `page_id`, `cache_timeout` | Get music feed by canonical ID |
| `V2TrackById` | `/v2/track/by/id` | `track_id`, `page_id`, `cache_timeout` | Get music feed by ID |
| `V2HashtagByName` | `/v2/hashtag/by/name` | `name`, `cache_timeout` | Get hashtag by name |
| `V2HashtagMediasTop` | `/v2/hashtag/medias/top` | `name`, `page_id`, `cache_timeout` | Find Instagram posts and Reels ranked by hashtag relevance (compatibility route for /gql/hashtag/medias) |
| `V2HashtagMediasRecent` | `/v2/hashtag/medias/recent` | `name`, `page_id`, `cache_timeout` | Find Instagram posts and Reels ranked by hashtag relevance (compatibility route for /gql/hashtag/medias) |
| `V2HighlightById` | `/v2/highlight/by/id` | `id`, `cache_timeout` | Get highlight by ID |
| `V2SearchHashtags` | `/v2/search/hashtags` | `query`, `page_token`, `cache_timeout` | Search hashtags |
| `V2SearchMusic` | `/v2/search/music` | `query`, `next_max_id`, `cache_timeout` | Search music |
| `V2FbsearchAccounts` | `/v2/fbsearch/accounts` | `query`, `page_token`, `cache_timeout` | Search accounts (users) |
| `V2FbsearchPlaces` | `/v2/fbsearch/places` | `query`, `cache_timeout` | Search Instagram places by name (compatibility route for /v2/location/search) |
| `V2FbsearchTopsearch` | `/v2/fbsearch/topsearch` | `query`, `next_max_id`, `cache_timeout` | Search Instagram top results (compatibility route for /gql/topsearch) |
| `V2FbsearchReels` | `/v2/fbsearch/reels` | `query`, `reels_max_id`, `cache_timeout` | Search Instagram top results that may include Reels (compatibility route for /gql/topsearch) |
| `GqlCommentsChunk` | `/gql/comments/chunk` | `media_id`, `sort_order`, `end_cursor`, `cache_timeout` | Get comments for a post (compatibility route for /v2/media/comments) |
| `GqlCommentsThreadedChunk` | `/gql/comments/threaded/chunk` | `media_id`, `comment_id`, `end_cursor`, `cache_timeout` | Get replies to a comment (compatibility route for /v2/media/comments/replies) |
| `GqlCommentLikersChunk` | `/gql/comment/likers/chunk` | `comment_id`, `end_cursor`, `cache_timeout` | Get comment likers list by comment ID (chunked) |
| `GqlTopsearch` | `/gql/topsearch` | `query`, `cache_timeout` | Search top content by keyword |
| `GqlMediaLikers` | `/gql/media/likers` | `media_id`, `cache_timeout` | Get media likers by media ID |
| `GqlMediaUsertags` | `/gql/media/usertags` | `media_ids`, `cache_timeout` | Get video usertags by media IDs |
| `GqlUserFollowersChunk` | `/gql/user/followers/chunk` | `user_id`, `force`, `end_cursor`, `cache_timeout` | Get user followers (chunked) |
| `GqlUserFollowingChunk` | `/gql/user/following/chunk` | `user_id`, `force`, `end_cursor`, `cache_timeout` | Get user following (chunked) |
| `GqlUserReposts` | `/gql/user/reposts` | `user_id`, `repost_next_max_id`, `flat`, `cache_timeout` | Get user reposts |
| `GqlUserClips` | `/gql/user/clips` | `user_id`, `max_id`, `sort_by_views`, `flat`, `cache_timeout` | Get user clips (reels) |
| `GqlUserMedias` | `/gql/user/medias` | `user_id`, `profile_grid_items_cursor`, `flat`, `cache_timeout` | Get user profile media (grid) |
| `V3FbsearchAccounts` | `/v3/fbsearch/accounts` | `query`, `page_token`, `cache_timeout` | Search users |
| `V3FbsearchPlaces` | `/v3/fbsearch/places` | `query`, `cache_timeout` | Search Instagram places by name (compatibility route for /v2/location/search) |
| `GqlHashtagMedias` | `/gql/hashtag/medias` | `name`, `page_id`, `cache_timeout` | Find Instagram posts and Reels ranked by hashtag relevance |
| `V2LocationSearch` | `/v2/location/search` | `query`, `lat`, `lng`, `cache_timeout` | Search Instagram places by name |
