Running GStreamer as a [supervisord](https://raw.github.com/sgjava/cvp/master/config/supervisord.conf) job
allows it to automatically restart if it fails for some reason. 

### Logs

Using Ubuntu:

* supervisord
    * /tmp/supervisord.log
* GStreamer
    * /home/<username>/gstreamer.log

###Error messages

* supervisord start:
    * Error: Another program is already listening on a port that one of our HTTP servers is configured to use.
      Shut this program down first before starting supervisord.
        * sudo unlink /tmp/supervisor.sock

* GStreamer:
    * Error: Execution ended after 000000000000 ns
         * This usually occurs when VideoLoop exits. Check VideoLoop.log for errors around the same time.
         
 * [CVP](https://github.com/sgjava/cvp/wiki/Troubleshooting) troubleshooting.
 