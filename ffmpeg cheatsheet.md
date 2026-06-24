ffmpeg
[GLOBAL FLAGS]
[INPUT FLAGS] -i INPUT
[FILTER FLAGS]
[ENCODER / CODEC FLAGS]
[BITRATE / LATENCY FLAGS]
[MUXER / OUTPUT FLAGS]
OUTPUT

If a flag is **before `-i`**, it affects **input**  
If it’s **after `-i`**, it affects **output**


global flags :
	-re                     # read input in real-time (LIVE STREAMING MUST)
	-y                      # overwrite
	-loglevel error|info|debug
	-stats
	-threads N

input flags : (should come before "-i /dev/video*")
	-f v4l2
	-framerate 30
	-video_size 1280x720
	-input_format mjpeg|yuyv422
	-rtsp_transport tcp|udp
	-timeout 5000000

filter flags(optional) :
	-vf scale=1280:720
	-vf fps=30
	-vf "scale=640:360,fps=20"

codec flags(imp) : 
	-c:v libx264
	-c:v h264_nvenc
	-c:v h264_nvmpi     # Jetson
	-c:v copy           # no encode
	
this comes after -c:v
	-preset ultrafast|veryfast
	-tune zerolatency
	-crf 18–28
	-preset lowlatency
	-bf 0               # NO B-FRAMES
	-g 15|30
	-keyint_min 15|30
	-sc_threshold 0

bitrate/latency flags:
	-b:v 4M
	-maxrate 4M
	-bufsize 4M
	-rc cbr              # hw encoders
	-fflags nobuffer
	-flags low_delay
	-use_wallclock_as_timestamps 1
	-avoid_negative_ts make_zero

OUTPUT :
	-f h264 udp://IP:PORT
	-f mpegts udp://IP:PORT
	-f rtsp rtsp://IP:PORT/stream
	-f flv rtmp://server/live/key


ffmpeg -re \
-f v4l2 -framerate 30 -video_size 1280x720 -input_format mjpeg \
-i /dev/video0 \
-c:v h264_nvmpi \
-preset lowlatency -bf 0 \
-g 15 -keyint_min 15 -sc_threshold 0 \
-rc cbr -b:v 4M -maxrate 4M -bufsize 4M \
-f h264 udp://10.42.0.51:5000


stream_cam() {
    local CAM_ID="${1:-0}"          # 1st arg: Camera ID (default: 0)
    local IP="${2:-127.0.0.1}"      # 2nd arg: Target IP (default: 127.0.0.1)
    local PORT="${3:-5000}"         # 3rd arg: Port (default: 5000)

    echo ">> Streaming /dev/video$CAM_ID to udp://$IP:$PORT..."

    ~/ffmpeg-nvmpi/bin/ffmpeg \
        -hide_banner -loglevel error \
        -fflags nobuffer \
        -flags low_delay \
        -f v4l2 -framerate 15 -video_size 1344x376 -input_format yuyv422 -i "/dev/video$CAM_ID" \
        -c:v h264_nvmpi \
        -b:v 300k -maxrate 300k -bufsize 300k \
        -g 15 -bf 0 \
        -preset ultrafast \
        -tune zerolatency \
        -f h264 "udp://$IP:$PORT?pkt_size=1316"
}


~/ffmpeg-nvmpi/bin/ffmpeg \
	-hide_banner \
	-fflags nobuffer \
	-flags low_delay \
	-f v4l2 -framerate 15 -video_size 1344x376 -input_format yuyv422 -i "/dev/video$CAM_ID" \
	-vf "rotate=PI" \
	-c:v h264_nvmpi \
	-b:v 300k -maxrate 300k -bufsize 300k \
	-g 15 -bf 0 \
	-preset ultrafast \
	-tune zerolatency \
	-f h264 "udp://$IP:$PORT?pkt_size=1316"


~/ffmpeg-nvmpi/bin/ffmpeg \
	-hide_banner \
	-fflags nobuffer \
	-flags low_delay \
	-f v4l2 -framerate 15 -video_size 1344x376 -input_format yuyv422 -i "/dev/video0" \
	-vf "hflip,vflip" \
	-c:v h264_nvmpi \
	-b:v 300k -maxrate 300k -bufsize 300k \
	-g 15 -bf 0 \
	-preset ultrafast \
	-tune zerolatency \
	-f h264 "udp://10.42.0.47:5000?pkt_size=1316"

