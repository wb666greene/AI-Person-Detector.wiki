# Three different camera types mounted for approximately the same field of view:
**From L to R, Lorex UHD (4K), Defender Security 4X manual zoom HD (1080p), Reolink 4X power zoom 5 Mpixel:**
![Three different camera types mounted for approximately the same field of view](https://github.com/wb666greene/AI-Person-Detector/blob/master/sample/example_cameras.jpg)

# Sample from these cameras viewing same "event":
**Defender HD (1080p) TV-CVI 4X zoom at max zoom:**
![Defender HD (1080p) TV-CVI 4X zoom at max zoom](https://github.com/wb666greene/AI-Person-Detector/blob/master/sample/Defender_HD_zoom.jpg)

**Lorex UHD (4K, 8 Mpixel) "standard" ~3.6mm lens TV-CVI camera:**
![Lorex UHD (4K, 8 Mpixel) TV-CVI camera](https://github.com/wb666greene/AI-Person-Detector/blob/master/sample/Lorex_UHD.jpg)

**Reolink 5 Mpixel POE 4X zoom netcam at max zoom:**
![Reolink 5 Mpixel POE 4X zoom netcam at max zoom](https://github.com/wb666greene/AI-Person-Detector/blob/master/sample/Reolink_5Mp_zoom.jpg)
Note that the 5 Mpixel camera at 4X max zoom is clear enough to read the license plate, so I've blacked it out, with the others you can't read the plate.

If you want images for facial recognition and/or Police ID, IMHO your resolution - field of view trade off starts at 5 Mpixel and 4X zoom (~12mm lens), compare these two examples, top 5Mp ~12mm, bottom 4K ~3.6mm:
![BadNeighbor5MPzoom](https://github.com/wb666greene/AI-Person-Detector/blob/master/sample/BadNeighbor.jpg)
![BadNeighbor4K](https://github.com/wb666greene/AI-Person-Detector/blob/master/sample/BadNeighbor4K.jpg)

# Some comments on cameras I've used:
[4K UHD (8 Mpixel) POE 4mm ~$130](https://smile.amazon.com/UltraHD-3840%C3%972160-Security-Original-DS-2CD2085FWD-I/dp/B07RXPCRCF/ref=sr_1_1?keywords=network+camera+model+DT085&qid=1580591216&s=electronics&sr=1-1)

[5 Mpixel POE Indoor 4X zoom PTZ ~$100](https://smile.amazon.com/Motorized-Varifocal-VK-IMBA8-ZSA-Compatible-Hikvision/dp/B07VZVYZYJ/ref=sr_1_3?keywords=4K%2BUHD%2Bzoom%2Bcamera&qid=1580588158&sr=8-3&th=1)
Not outdoor rated, but I wanted to play with PTZ.  The zoom/autofocus yield great images, seems to go to slow shutter speeds to try and keep color images with dull lighting making it prone to motion blur on moving persons.  This doesn't seem to hurt the AI detection.  If someone is not supposed to be there the alert is all you need, but deciding if its person A or person B before taking action, might be difficult.  I haven't fully explored the settings so perhaps this can be improved.  The Pan and Tilt is likely too jerky and slow for tracking, but it sure is nice to only go up on a ladder once to install and setup a camera!  Other than not being outdoor rated, the largest negative is the Onvif snapshot is lame D1 resolution, so it'll need to use rtsp streaming.

[4K UHD (8 Mpixel) 4X zoom ~$120](https://smile.amazon.com/Motorized-Varifocal-VK-IMBA8-ZSA-Compatible-Hikvision/dp/B07VWQLNXR/ref=sr_1_3?keywords=4K%2BUHD%2Bzoom%2Bcamera&qid=1580588158&sr=8-3&th=1)
I've not actually used this one, but its from the same company as the above camera, gaining better resolution but losing the Pan and Tilt.  The narrower the field of view, the more cameras you'll need to cover the area, but the higher the likelihood of getting an image of sufficient quality for a Police identification.  My Holy grail camera when I replace the TV-CVI DVRs with NVRs will be 4K UHD with 4X power zoom.  When these become available for <$100 I will probably make the switch.

