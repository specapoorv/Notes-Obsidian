ffmpeg \
        -fflags nobuffer -flags low_delay \
        -f v4l2 -framerate 15 -video_size 800x480 -input_format yuyv422 \
        -i /dev/video2 \
        -preset ultrafast -tune zerolatency \
         -g 45 -bf 0 -sc_threshold 0 \
        -maxrate 5M -bufsize 10M \
        -f mpegts udp://10.42.0.252:5000

ffmpeg \
        -fflags nobuffer -flags low_delay \
        -f v4l2 -framerate 15 -video_size 1344x376 -input_format yuyv422 \
        -i "$DEVICE" \
        -c:v libx264 -preset ultrafast -tune zerolatency \
        -crf "$CRF" -g 45 -bf 0 -sc_threshold 0 \
        -maxrate 5M -bufsize 10M \
        -f mpegts udp://${IP_ADDR}:${PORT}?pkt_size=1316
