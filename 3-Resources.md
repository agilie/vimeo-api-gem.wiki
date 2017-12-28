## Universal API call

As long as not all the API endpoints are implemented in "Ruby Way" you can make any request 
with a universal wrapper i.e

```ruby
Vimeo.resource.get('/api/resource/id/etc')
```

Available actions are `get`, `post`, `put`, `patch` and `delete`

For example
```ruby
# Get all videos a user has liked
Vimeo.resource.get('/me/likes')

# Add video to an album
Vimeo.resource.put("/me/albums/#{album_id}/videos/#{video_id}")

# Delete a channel
Vimeo.resource.delete("/channels/#{channel_id}")
```

## Working with resources

Description of current resources ideology 