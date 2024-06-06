Here you'll find my ramblings regarding this project. I have been having an extremely fun time working on this so I wanted to note down some of my thoughts on why I made the decisions I did, or just how something works that I felt mildly proud about. 


***


### [5th June, 2024]
The server is showing great promise. It can transcode files on the fly, in a structured and predictable manner. User and library creation is also functional. The only things left before a beta release are a metadata matcher so each file is organized under a show (or movie in case of multiple formats), more options to add subtitles or change audio tracks, and an actual client for the server. 

I might be getting slightly ahead of myself but I genuinely think I can get an actual beta out in the next 30 days. The client is also showing promise as Flutter allows extremely fast prototyping, but it is not my main priority for now and can be replaced at any time. My goal for the server is to be as portable as possible so any HLS player, even just standard ffplay, can play the video files correctly. 

My focus over the past week has been ensuring seeking works correctly, even while a video is being transcoded live. This is an essential part of the project and without it is useless. I have finally gotten it to work somewhat consistently but MPV and ffplay still cannot play the videos properly, though they read the file with no problem (at least according to the logs). I suspect the issue lies within the .m3u8 file I generate but it can be anything else. For now, I will be brushing this problem under the carpet and hoping when I build my client I am able to gain a better understanding of whats happening. 