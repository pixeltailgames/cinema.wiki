| Variable   | Default    | Description |
|:-----------|:----------:|:------------|
| cinema_url      | [URL](http://pixeltailgames.github.io/cinema/) | Web URL loaded as the default theater screen. |
| cinema_skip_ratio | 0.66 | Ratio of players, between 0-1, required to voteskip a video. |
| cinema_queue_mode | 2 | 1 = Videos may be voted up or down<br>2 = Videos are played in the order they're requested |
| cinema_allow_url | 0 | Allow any arbitrary URL to be set in private theaters, including plain HTML. May have to request the URL using `cinema_video_request '<url>'`. |
| cinema_allow_reset | 0 | Reset the theater after all players have left. |
| cinema_allow_voice | 0 | Players can talk among themselves inside of theaters. |
| cinema_allow_3dvoice | 1 | Use 3D voice chat. |
| cinema_video_duration_max | 10800 | Maximum duration of a video (in seconds) that can be requested in a public theater. |