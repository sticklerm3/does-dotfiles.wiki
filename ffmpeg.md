# ffmpeg 

## Converting video format 

`$  ffmpeg -i  video.flv  video.mpg`

## Extracting audio from video 

`$ ffmpeg -i video.mp4 -vn -ab 256 audio.mp3`

The -vn switch extracts the audio portion from a video and we are using the -ab switch to save the audio as a 256kbps MP3 audio file.

