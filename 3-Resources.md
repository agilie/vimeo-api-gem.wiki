## Ideology



## API methods

#### Albums
https://developer.vimeo.com/api/endpoints/albums

| API Endpoint | Gem Action |
| --- | --- |
| Create an album | `Vimeo.user.albums.create` |
| Get all users' albums | `Vimeo.user.albums.index` |
| Get an album | `Vimeo.user.albums(album_id).show` |
| Edit an album | `Vimeo.user.albums(album_id).update` |
| Delete an album | `Vimeo.user.albums(album_id).destroy` |
| Add a video to an album | `Vimeo.user.albums(album_id).add_video(video_id)` |
| Set multiple videos to an album | `Vimeo.user.albums(album_id).add_videos(video_ids)` |
| Get all videos in an album | `Vimeo.user.albums(album_id).get_videos` |
| Get a video within an album | `Vimeo.user.albums(album_id).get_video(video_id)` |
| Delete a video from an album | `Vimeo.user.albums(album_id).delete_video(video_id)` |

#### Categories
https://developer.vimeo.com/api/endpoints/categories

| API Endpoint | Gem Action |
| --- | --- |
| Categorize a video |
| Check for a video in a category |
| Check if a user follows a category |
| Get a category |
| Get all categories |
| Get all categories a user follows |
| Get all categories a video is in |
| Get all channels for a category |
| Get all groups for a category |
| Get all videos in a category |
| Subscribe a user to a category |
| Unsubscribe a user from a category |

#### Channels
https://developer.vimeo.com/api/endpoints/channels

| API Endpoint | Gem Action |
| --- | --- |
| Add a moderator to a channel |
| Add a tag to a channel |
| Add a video to a channel |
| Add moderators to a channel |
| Add multiple categories for a channel |
| Add videos to a channel |
| Assign many tags to a channel |
| Categorize a channel |
| Check if a tag has been added to a channel |
| Check if a user follows a channel |
| Create a channel |
| Delete a category from a channel |
| Delete a channel |
| Delete a tag from a channel |
| Delete a video from a channel |
| Disallow a user from viewing a private channel |
| Edit a channel |
| Enable a user to view a private channel |
| Get a channel |
| Get a video in a channel |
| Get all categories for a channel |
| Get all channels |
| Get all channels a user is subscribed to |
| Get all followers of a channel |
| Get all moderators for a channel |
| Get all users who can view a private channel |
| Get all videos in a channel |
| Gets a moderator of a channel |
| List a channel's tags |
| Manage a list of users who can view a private channel |
| Remove moderators from a channel |
| Remove videos from a channel |
| Replace list of moderators for a channel |
| Subscribe a user to a channel |
| Unsubscribe a user from a channel |

#### Groups
https://developer.vimeo.com/api/endpoints/groups

| API Endpoint | Gem Action |
| --- | --- |
| Add a video to a group |
| Check if user has joined a group |
| Create a group |
| Delete a group |
| Delete a video from a group |
| Get a group |
| Get a video in a group |
| Get all groups |
| Get all groups a user has joined |
| Get all members of a group |
| Get all videos in a group |
| Join a group |
| Leave a group |

#### Likes
https://developer.vimeo.com/api/endpoints/likes

| API Endpoint | Gem Action |
| --- | --- |
| Check if a user has liked a video |
| Get all users who have liked this video |
| Get all users who liked videos in an On Demand page |
| Get all videos a user has liked |
| Like a video |
| Unlike a video |