This page contains a brief understanding of how the server handles certain core aspects such as auth, and playback. This can help you build your own client, or perhaps even contribute to the repository. You can create an issue if you want to suggest adding an explanation for any other feature.

> Since this project is in an early stage, many features have not been implemented and will contain a note accordingly. The design/logic for these will be subject to change. 


# Auth

## Access Token

All requests requiring privileged access need an access token in the header of each request
```
Authorization: "Bearer {token}"
```
This token is a JWT created by the server using the `/auth/login` route and is used by the server to keep track of device sessions. 


## Creating Users 

When the server is initialized for the first time it will be in "wizard" mode. Until it is in wizard mode it will only create/update a single Admin user. Since the wizard mode implies that it is a new configuration, no authorization is required by the client to create the Admin user.

Once the admin is created and the server is out of wizard mode, future new accounts require a [Access Token](#Access-Token) from the admin user or other high-privileged users. 


# Playback

## Transcoded Video
> This feature has not been implemented and thus the design is subject to change

To dynamically create a stream for the user the server will use [ffmpeg](https://ffmpeg.org/) to create an [HLS](https://en.wikipedia.org/wiki/HTTP_Live_Streaming) stream. 

When the content is added to the library, the server can manually create a [.m3u8](https://en.wikipedia.org/wiki/M3U) file that details an arbitrary location for each .ts file without actually creating them.

The location of each .ts file is then proxied by the server. If the server has not created the .ts file, and there is no pre-existing transcoder active within 3 seconds of that timestamp, it will stop any active transcoders, and create a new transcoder starting at that timestamp. This will allow the user to scroll ahead with minimal buffer, and without pre-transcoding every video. 