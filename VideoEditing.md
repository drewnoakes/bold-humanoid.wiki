A good tool for video editing on Linux is...

# KDenLive

(This is an application I use infrequently so these are really just some notes to myself)

Version 0.9.6

## Rendering

The bundled YouTube preset is too low quality. Use H.264 instead (under _File rendering_) but increase the bitrate to the maximum on offer (25000). The full export params resemble:

    f=mp4 hq=1 acodec=aac ab=%audiobitrate+'k' ar=48000 pix_fmt=yuv420p vcodec=libx264 minrate=0 vb=%bitrate+'k' g=250 bf=3 b_strategy=1 subcmp=2 cmp=2 coder=1 flags=+loop flags2=dct8x8 qmax=51 subq=7 qmin=10 qcomp=0.6 qdiff=4 trellis=1 aspect=%dar pass=%passes