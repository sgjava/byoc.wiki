Running GStreamer as a [supervisord](https://raw.github.com/sgjava/cvp/master/config/supervisord.conf) job
allows it to automatically restart if it fails for some reason. 

### Logs

Using Ubuntu:

* supervisord
    * /tmp/supervisord.log

###Error messages

* supervisord start:
    * Error: Another program is already listening on a port that one of our HTTP servers is configured to use.
      Shut this program down first before starting supervisord.
        * sudo unlink /tmp/supervisor.sock


* gstreamer:
    * Error: Execution ended after 000000000000 ns
         * This usually occurs when the framerate is too high for gstreamer pipeline to handle. Keep lowering FPS until these errors go away.
    * Error: Corrupt JPEG data: premature end of data segment
         * This usually occurs when the framerate is too high for gstreamer pipeline to handle. Keep lowering FPS until these errors go away.
 