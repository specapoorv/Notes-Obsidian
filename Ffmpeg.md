Bitrate is **how much data the encoder compresses the raw frames into per second**

flag = -b:v 4m  = target bitrate for video 
we can add -maxrate = maximum allowed bitrate during variable bitrate (VBR)
- Meaning: average 4 Mbps, but can spike up to 5 Mbps.

-bufsize = encoder buffer size controls how much bitrate can fluctuate 
like it stores the encoded data before sending it out 
encoder waits to fill buffer and sends it 
so more buffer size increases latency 
and if scene is complex it allows for bitrate to go higher 



Constant vs Variable Bitrate**

|Mode|Description|
|---|---|
|CBR (Constant Bitrate)|Keeps bitrate **fixed** at target. Easier for streaming, less CPU control.|
|VBR (Variable Bitrate)|Allows bitrate to fluctuate depending on scene complexity. Saves bandwidth for simple scenes, spends more for complex scenes.|

- NVMPi uses **mostly VBR internally**, but you can control it with `-b:v`, `-maxrate`, `-bufsize`.

| Flag                   | Meaning                                                                                                                                                                   |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `-f v4l2`              | Specifies the input format as **Video4Linux2**, the standard Linux API for webcams/CSI cameras. Ensures direct capture from `/dev/video*`.                                |
| `-framerate 30`        | Captures video at **30 frames per second**. Must be supported by the camera.                                                                                              |
| `-video_size 1280x720` | Captures video at a resolution of 1280×720.                                                                                                                               |
| `-i /dev/video0`       | Input device. `/dev/video0` is usually the first webcam/CSI camera.                                                                                                       |
| `-c:v h264_nvmpi`      | Use **Jetson hardware encoder (NVMPi)** to encode H.264 video. Offloads encoding from CPU.                                                                                |
| `-b:v 4M`              | Target **video bitrate** = 4 Mbps. Higher = better quality, more network usage.                                                                                           |
| `-tune zerolatency`    | Tuning for **minimal buffering** and **lowest possible latency**, useful for live streaming/robotics.                                                                     |
| `-g 30`                | **GOP size** = 30 frames → a keyframe every 30 frames (for 30 fps, keyframe every 1 second). Smaller = more frequent keyframes, better for seeking/low-latency streaming. |

GOP is group of pictures = sequence of frames (some shit i dont understand) 

|   |   |
|---|---|
|`-fflags nobuffer`|Tells FFmpeg **not to buffer input**, useful for live camera capture.|

|                    |                                                                                      |
| ------------------ | ------------------------------------------------------------------------------------ |
| `-flags low_delay` | Requests **low-delay encoding**. Works with `-tune zerolatency` to minimize latency. |

|Flag|Meaning|
|---|---|
|`-f mpegts`|Forces the **output format** to MPEG-TS (Transport Stream), suitable for **UDP streaming**.|
|`udp://192.168.1.100:5000`|**Destination address and port** for the UDP stream. Replace with the IP of your receiver or PC.|
~/ffmpeg-nvmpi/bin/ffmpeg \
-f v4l2 -framerate 15 -video_size 1280x720 -i /dev/video0 \
-c:v h264_nvmpi -b:v 4M -tune zerolatency -g 15 \
-fflags nobuffer -flags low_delay \
-f mpegts udp://10.42.64.219

~/ffmpeg-nvmpi/bin/ffmpeg \
-f v4l2 -framerate 7.5 -video_size 1280x720 -i /dev/video0 \
-c:v h264_nvmpi -b:v 4M -tune zerolatency \
-fflags nobuffer -flags low_delay \
-f mpegts udp://10.42.64.219:5000

~/ffmpeg-nvmpi/bin/ffmpeg \
-f v4l2 -framerate 15 -video_size 640x360 -i /dev/video0 \
-c:v h264_nvmpi -b:v 4M -tune zerolatency \
-fflags nobuffer -flags low_delay \
-f mpegts udp://10.42.64.219:5000  = 3s latency

~/ffmpeg-nvmpi/bin/ffmpeg \
-f v4l2 -framerate 15 -video_size 640x360 -i /dev/video0 \
-c:v hevc_nvmpi -b:v 4M -tune zerolatency \
-fflags nobuffer -flags low_delay \
-f mpegts udp://10.42.64.219:5000 =2s latency
with hevc sometimes it whos grey frames 

ffmpeg \
-f v4l2 -framerate 15 -video_size 640x360 -i /dev/video0 \
-b:v 4M -fflags nobuffer -flags low_delay \
-f mpegts udp://10.112.183.76/5000

v4l2-ctl --list-formats-ext -d /dev/video0


Input #0, video4linux2,v4l2, from '/dev/video0':
  Duration: N/A, start: 7108.825124, bitrate: 55296 kb/s
  Stream #0:0: Video: rawvideo (YUY2 / 0x32595559), yuyv422, 640x360, 55296 kb/s, 15 fps, 15 tbr, 1000k tbn
Stream mapping:
  Stream #0:0 -> #0:0 (rawvideo (native) -> mpeg2video (native))
Press [q] to stop, [?] for help
Output #0, mpegts, to 'udp://10.112.183.76/5000':
  Metadata:
    encoder         : Lavf61.7.100
  Stream #0:0: Video: mpeg2video (4:2:2), yuv422p(tv, progressive), 640x360, q=2-31, 4000 kb/s, 15 fps, 90k tbn
      Metadata:
        encoder         : Lavc61.19.101 mpeg2video
      Side data:
        cpb: bitrate max/min/avg: 0/0/4000000 buffer size: 0 vbv_delay: N/A
[vost#0:0/mpeg2video @ 0xaaab028f4720] Error submitting a packet to the muxer: Invalid argument
    Last message repeated 1 times
[out#0/mpegts @ 0xaaab02880130] Error muxing a packet
[out#0/mpegts @ 0xaaab02880130] Task finished with error code: -22 (Invalid argument)
[out#0/mpegts @ 0xaaab02880130] Terminating thread with return code -22 (Invalid argument)
[out#0/mpegts @ 0xaaab02880130] Error writing trailer: Invalid argument
[out#0/mpegts @ 0xaaab02880130] Error closing file: Invalid argument
[out#0/mpegts @ 0xaaab02880130] video:33KiB audio:0KiB subtitle:0KiB other streams:0KiB global headers:0KiB muxing overhead: 4.244212%
frame=    1 fps=0.0 q=4.0 Lsize=      35KiB time=00:00:00.06 bitrate=4241.3kbits/s speed=0.931x    
Conversion failed!



~/ffmpeg-nvmpi/bin/ffmpeg \
-f v4l2 -framerate 15 -video_size 640x360 -i /dev/video0 \
-c:v hevc_nvmpi -b:v 4M \
-fflags nobuffer -flags low_delay \
-f mpegts udp://10.42.64.219:5000
bruh without tune zero latency it had 1.5s some latency

~/ffmpeg-nvmpi/bin/ffmpeg \
-f v4l2 -framerate 15 -video_size 640x360 -i /dev/video0 \
-c:v hevc_nvmpi -b:v 8M \f
-fflags nobuffer -flags low_delay \
-f mpegts udp://10.42.64.219:5000
2

ok so these grey frames are because of wifi jitter if some frames drops hevc is sensitive enough to drop other frames also

h.264 is more reliable but has little higher bandwidht

ok so more bitrate more bandwidth but also better quality and less framedrops but i tested on iitmwifi and still there are lots of grey frames

~/ffmpeg-nvmpi/bin/ffmpeg \I
-f v4l2 -framerate 15 -video_size 640x360 -i /dev/video0 \
-c:v hevc_nvmpi -b:v 2M \
-fflags nobuffer -flags low_delay \
-f mpegts udp://10.42.64.219:5000

now latency was like 2 seconds but because of bitrate bandwidth was also low 
also there were some grey frames lets try h.264

~/ffmpeg-nvmpi/bin/ffmpeg \
-f v4l2 -framerate 15 -video_size 640x360 -i /dev/video2 \
-c:v h264_nvmpi -b:v 2M \
-fflags nobuffer -flags low_delay \
-f mpegts udp://10.42.64.219:5001

bandwidth also low smooth and good overall, grey frames also low 

~/ffmpeg-nvmpi/bin/ffmpeg \
-f v4l2 -framerate 15 -video_size 640x360 -i /dev/video2 \
-c:v h264_nvmpi -b:v 1M \
-fflags nobuffer -flags low_delay \
-f mpegts udp://10.42.64.219:5001

ffmpeg \
-f v4l2 -framerate 15 -video_size 640x360 -i /dev/video2 \
-b:v 1M -tune zerolatency \
-fflags nobuffer -flags low_delay \
-f mpegts udp://10.128.50.76:5001

ffplay -probesize 32 -sync ext INPUT udp://10.128.50.59:5001      
## main

ffmpeg \
-f v4l2 -framerate 15 -video_size 640x360 -i /dev/video2 \
-b:v 1M \
-vf "drawtext=text:text='%{localtime}':x=10:y=10:fontcolor=white:fontsize=24" \
-fflags nobuffer -flags low_delay \
-f mpegts udp://10.128.50.76:5001


lowering this bitrate directly gave like 1 second latency 


~/ffmpeg-nvmpi/bin/ffmpeg \
-f v4l2 -framerate 15 -video_size 640x360 -i /dev/video4 \
-c:v h264_nvmpi -b:v 1M \
-fflags nobuffer -flags low_delay \
-f mpegts udp://10.42.64.219:5002






~/ffmpeg-nvmpi/bin/ffmpeg \
-f v4l2 -framerate 15 -video_size 640x360 -i /dev/video2 \
-c:v h264_nvmpi -b:v 1M \
-fflags nobuffer -flags low_delay \
-f mpegts srt://10.42.64.219:5001

ffmpeg \
-f v4l2 -framerate 15 -video_size 640x360 -i /dev/video2 \
-c:v h264_nvmpi -b:v 1M \
-fflags nobuffer -flags low_delay \
-f mpegts srt://10.42.64.219:5001


ffmpeg \
-f v4l2 -framerate 15 -video_size 640x360 -i /dev/video2 \
-c:v h264_nvmpi -b:v 1M \
-fflags nobuffer -flags low_delay \
-f mpegts srt://10.146.176.76:5001


https://docs.nvidia.com/metropolis/deepstream/dev-guide/text/DS_plugin_gst-nvjpegdec.html
(a way to convert mjpeg to nvmm)

do decode to fd for nvjepgdecoder 


g++ mjpeg_to_nvmm.cpp \
>     /usr/src/jetson_multimedia_api/samples/common/classes/NvBuffer.cpp \
>     /usr/src/jetson_multimedia_api/samples/common/classes/NvElement.cpp \
>     /usr/src/jetson_multimedia_api/samples/common/classes/NvElementProfiler.cpp \
>     /usr/src/jetson_multimedia_api/samples/common/classes/NvJpegDecoder.cpp \
>     /usr/src/jetson_multimedia_api/samples/common/classes/NvLogging.cpp \
>     /usr/src/jetson_multimedia_api/samples/common/classes/NvUtils.cpp \
>     /usr/src/jetson_multimedia_api/samples/common/classes/NvBufSurface.cpp \
>     -I/usr/src/jetson_multimedia_api/include \
>     -I/usr/src/jetson_multimedia_api/include/libjpeg-8b \
>     -I/usr/src/jetson_multimedia_api/samples/common/classes \
>     -L/usr/lib/aarch64-linux-gnu/tegra \
>     -lnvbufsurface -lnvbufsurftransform -lnvjpeg \
>     -o mjpeg_to_nvmm



main compilation

g++ mjpeg_to_nvmm.cpp \
    /usr/src/jetson_multimedia_api/samples/common/classes/NvBuffer.cpp \
    /usr/src/jetson_multimedia_api/samples/common/classes/NvElement.cpp \
    /usr/src/jetson_multimedia_api/samples/common/classes/NvElementProfiler.cpp \
    /usr/src/jetson_multimedia_api/samples/common/classes/NvJpegDecoder.cpp \
    /usr/src/jetson_multimedia_api/samples/common/classes/NvLogging.cpp \
    /usr/src/jetson_multimedia_api/samples/common/classes/NvUtils.cpp \
    /usr/src/jetson_multimedia_api/samples/common/classes/NvBufSurface.cpp \
    -I/usr/src/jetson_multimedia_api/include \
    -I/usr/src/jetson_multimedia_api/include/libjpeg-8b \
    -I/usr/src/jetson_multimedia_api/samples/common/classes \
    -L/usr/lib/aarch64-linux-gnu/tegra \
    -lnvbufsurface -lnvbufsurftransform -lnvjpeg \
    -o mjpeg_to_nvmm

```
./configure \
  --enable-nvmpi \
  --enable-libsrt \
  --enable-protocol=srt \
  --enable-gpl \
  --enable-nonfree \
  --enable-libx264 \
  --enable-libx265 \
  --enable-libopus \
  --enable-libmp3lame \
  --enable-libfreetype \
  --enable-libdrm \
  --enable-postproc \
  --enable-swscale \
  --enable-swresample \
  --enable-pthreads \
  --enable-filters \
  --enable-shared \
  --enable-libv4l2
```


```
ffmpeg \
-f v4l2 -framerate 15 -video_size 640x360 -i /dev/video2 \
-b:v 4M \
-f mpegts udp://10.42.0.252/5000
```


ffmpeg \
-f v4l2 -framerate 15 -video_size 640x360 -i /dev/video2 \
-c:v \
-b:v 4M -maxrate 4M -bufsize 4M \
-fflags nobuffer -flags low_delay \
-f mpegts udp://172.20.10.2:5000


ffmpeg \
-f v4l2 -framerate 30 -video_size 640x360 -i /dev/video2 \
-c:v libx264 -tune zerolatency \
-b:v 4M -maxrate 4M -bufsize 1M \
-fflags nobuffer -flags low_delay \
-f mpegts udp://10.42.0.252/5000


ffmpeg -f v4l2 -framerate 15 -video_size 640x360 -i /dev/video2 \
-c:v libx265 -preset ultrafast -tune zerolatency \
-f mpegts udp://172.20.10.2:5000

ffmpeg -f v4l2 -framerate 15 -video_size 640x360 -i /dev/video2 \
-c:v libx265 -tune zerolatency \
-f mpegts udp://172.20.10.2:5000

ffmpeg -f v4l2 -framerate 15 -video_size 640x360 -i /dev/video2 \
-c:v libx265 -tune zerolatency \
-f mpegts udp://10.42.0.252:5000


ffmpeg -f v4l2 -framerate 10 -video_size 640x360 -i /dev/video2 \
-c:v libx265 -preset ultrafast  -tune zerolatency \
	-f mpegts udp://10.42.0.252:5000 


ffmpeg -f v4l2 -framerate 10 -video_size 640x360 -i /dev/video4 \
-c:v libx265 -preset ultrafast  -tune zerolatency \
	-f mpegts udp://10.42.0.252:5001
