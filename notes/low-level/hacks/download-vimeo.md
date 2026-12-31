# Vimeo protected, paid video

In devtools you see it downloads in little 4mb chunks every few seconds. Use yt-dlp to download it complete.  
In devtools network tab type `playlist`  

e.g.
```
/exp=1798671460~acl=%2F24c7355e-6d5e-44...v2/playlist/av/24c7355e/avf/b2654dfd/media.m3u8
/exp=1798671460~acl=%2F24c7355e-6d5e-4....v2/playlist/av/24c7355e/avf/c7fd835c/media.m3u8
/exp=1798671460~acl=%2F24c7355e-6d5e-4....v2/playlist/av/24c7355e/avf/e619c3d3/media.m3u8
/exp=1798671460~acl=%2F24c7355e-6d5e-4....prot/cXNyPTE/playlist.m3u8
```

1. **Playlist #1 (`b2654dfd`)** → **AUDIO** (`&st=audio`)  
2. **Playlist #2 (`c7fd835c`)** → **540p VIDEO** (`&st=video`) — this is the one you accidentally downloaded earlier, only video, no audio!  
3. **Playlist #3 (`e619c3d3`)** → **1080p VIDEO** (`&st=video`)  
4. **Playlist #4** → **MASTER playlist** (the main index file that lists every quality + separate audio track)  

Use the last one, full playlist. Quickly copy curl bash while the token is still active.  
Create a CLI command, with all the headers added. Execute, wait till it downloads full video with audio. yt-dlp auto picks higher quality.  

```
yt-dlp \
-o "filename.mp4" \
--add-header "accept: */*" \
--add-header "accept-language: en-US,en;q=0.9" \
--add-header "cache-control: no-cache" \
--add-header "origin: https://player.vimeo.com" \
--add-header "pragma: no-cache" \
--add-header "priority: u=1, i" \
--add-header "referer: https://player.vimeo.com/" \
--add-header "sec-ch-ua: \"Brave\";v=\"159\", \"Not/A)Brand\";v=\"8\", \"Chromium\";v=\"159\"" \
--add-header "sec-ch-ua-mobile: ?0" \
--add-header "sec-ch-ua-platform: \"Windows\"" \
--add-header "sec-fetch-dest: empty" \
--add-header "sec-fetch-mode: cors" \
--add-header "sec-fetch-site: cross-site" \
--add-header "sec-gpc: 1" \
--add-header "user-agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36" \
"https://vod-adaptive-ak.vimeocdn.com/exp=1798671460~acl=%2F24c7asdasd-asdas-123a-951a-s2d1a2s3da%2Asdasd%33fyjuyk156k51t5gs56rg56areg15t6h56tjhyt5j1ty56j1ty5%2F%2A~hmac=rgerg23re1g56a1th1rt1gargf1reg1rth651bsar6g15ae1gaegerg65er1g5er/2a3sd3-asds-dasdc-32b3-56wef156ewef/psid=r1g2e3rg2a3r1greg6gre89ga1er98ga1ergaer651aer5aerg/v2/playlist/av/a3s2d13a/avf/a3s2d1a/media.m3u8?pathsig=as321das~asdsade1ff165fgre1g56reg1ae2r3g1re23g2earg1&qsr=1&r=3as2d1as2d13as%3D&st=video"
```

The last line, is the full url of that master playlist.  

Chinese AI to the resque. Claude refused to help.