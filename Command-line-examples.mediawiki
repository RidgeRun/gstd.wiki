== Running gstd - the streaming media server ==

Once the streaming media server has been [[Building GStreamer Daemon | built]], running gstd is easy.

<pre>
gstd &
</pre>

I you are on an embedded system that uses custom Linux drivers to access any hardware accelerators, you might need to load some driver modules and manually start D-Bus first.

<pre>
loadmodules
dbus-daemon --system
</pre>

The GStreamer Daemon registers with the D-Bus Daemon and then patiently waits for a client to create and control a pipeline.

If you already have a GStreamer Daemon running, you will get the error:

<pre>
Failed to obtain primary ownership of the service
This usually means there is another instance of gstd already running
</pre>

You can kill the streaming media server by issuing the command

<pre>
killall gstd
</pre>

== Monitoring D-Bus messages ==

If you want to monitor the d-bus messages being exchanged with GStreamer Daemon, run

<pre>
dbus-monitor --session
</pre>

== Command line streaming media client ==

GStreamer Daemon includes a ''gst-launch'' style client.  The client can be used to invoke any of the methods supported by the streaming media server.

The command line streaming media client syntax is

<pre>
gst-client &lt;command&gt; &lt;argument 1&gt; ...  &lt;argument n&gt;
</pre>

To see the options or flags available on gst-client, you could enter:

<pre>
gst-client --help
</pre>

By the moment, it has three flags available:
<pre>
 -p, --by_path            Pipeline path, for which command will be apply.Usage:-p &lt;path&gt;
 -s, --enable_signals     Flag to enable the signals reception.Usage:-s &lt;1&gt;
 -d, --debug              Flag to enable the server message,useful just with 'create' command.Usage:-d &lt;1&gt;
</pre>


gst-client has two operation modes, everything on the command line, or interactive.  When you want to control an existing pipeline using the command line (non-interactive), you need to use the option '-p' to specify in which pipeline you want to apply the command.  The argument to the -p pipeline path argument is either the full path returned by the ''create'' command, e.g. <tt>/com/ridgerun/gstreamer/gstd/pipe0</tt>, or just the number at the end; zero in this case.

The '-s' is useful only in interactive console mode to monitor signals on the active pipeline.

=== Interactive Console ===

To open the interactive console, you need to run gst-client without any parameters (but you can include flags).

=== Executing Commands === 
  
To know which commands are available,execute:

<pre>
gst-client help
</pre>

The response will show a description of each command, as follows:

<pre>
Request the syntax of an specific command with "help <command>".
This is the list of supported commands:
 create:	Creates a new pipeline and returns the dbus-path to access it
 destroy:	Destroys the pipeline specified by_path(-p) or the active pipeline
 play:	Sets the pipeline specified by_path(-p) or the active pipeline to play state
 ready:	Sets the pipeline specified by_path(-p) or the active pipeline to ready state
 pause:	Sets the pipeline specified by_path(-p) or the active pipeline to pause state
 null:	Sets the pipeline specified by_path(-p) or active pipeline to null state
 aplay:	Sets the pipeline to play state, it does not wait the change to be done
 aready:	Sets the pipeline to ready state, it does not wait the change to be done
 apause:	Sets the pipeline to pause state, it does not wait the change to be done
 anull:	Sets the pipeline to null state, it does not wait the change to be done
 set:	Sets an element's property value of the pipeline
 get:	Gets an element's property value of the pipeline
 get-duration:	Gets the pipeline duration time
 get-position:	Gets the pipeline position
 sh:	Execute a shell command using interactive console
 get-state:	Get the state of a specific pipeline(-p flag) or the active pipeline
 list-pipes:	Returns a list of all the dbus-path of the existing pipelines
 ping:	Shows if gstd is alive
 active:	Sets the active pipeline,if no <path> is passed:it returns the actual active pipeline
 seek:	Moves current playing position to a new one
 skip:	Skips a period, if period is positive: it moves forward, if negative: it moves backward
 speed:	Changes playback rate:
	*rate>1.0: fast-forward playback,
	*rate<1.0: slow-forward playback,
	*rate=1.0: normal speed.
	When rate is negative: it enables fast|slow-reverse playback 
 exit:	Exit active console
 quit:	Quit active console
</pre>

You can ask for syntax help for a specific command, using:

<pre>
gst-client help  &lt;command&gt;
</pre>

For example:
<pre>
gst-client help set

Command: set
Description: Sets an element's property value of the pipeline(option -p needed)
Syntax: -p <path> set <element_name> <property_name> <data-type> <value>
</pre>

Where the supported <data-type>s include: boolean, integer, int64, and string.

=== Creating a pipeline ===

Creating a pipeline leaves the GStreamer bus in the NULL [http://gstreamer.freedesktop.org/data/doc/gstreamer/stable/gstreamer/html/GstElement.html#GstState state].  The pipeline needs to be in the PLAYING state before anything happens.

General format:

<pre>
gst-client create &lt;gst-launch style pipeline&gt;
</pre>

Examples:

<pre>
gst-client --session create "videotestsrc ! warptv ! ffmpegcolorspace ! ximagesink"
</pre>

or

</pre>
gst-client --session create "audiotestsrc wave=8 ! audioecho delay=1000000 intensity = 0.2 feedback=1 ! audioconvert ! alsasink"
</pre>

The response will be 
<pre>
Pipeline path created: /com/ridgerun/gstreamer/gstd/pipe0
</pre>

Now, the pipeline you have just created, is a dbus-object, and its path is the one specified. You will need the path to manipulate a particular pipeline. You can create up to 20 pipelines.

=== Playing a pipeline ===

When you create a pipeline, it is in the NULL state.  To start the pipeline you need to set it to the PLAY.  This is true for pipelines that record as well.

General format:

<pre>
gst-client -p <path> &lt;pipeline path returned by gst-client create&gt; play
</pre>

Example:

<pre>
gst-client --session -p /com/ridgerun/gstreamer/gstd/pipe0 play
</pre>

or, more simply

<pre>
gst-client --session -p 0 play
</pre>

== Ubuntu Host Example Session ==

Start GStreamer Daemon on the D-Bus session bus:

<pre>
gstd --session &
</pre>

Verify GStreamer Daemon is alive:

<pre>
gst-client --session ping
</pre>

You should get a pong response.

Create a pipline to play audio.  Note that the mad decoder doesn't support trickplay, so ffdec_mp3 is used instead.

<pre>
gst-client --session create "filesrc name=fsrc location=/opt/media/bbb.mp3 ! mp3parse ! ffdec_mp3 ! pulsesink"
</pre>

Play and pause the pipeline a few times:

<pre>
gst-client --session -p 0 play
gst-client --session -p 0 pause
gst-client --session -p 0 play
</pre>

Jump around in the audio file:

<pre>
gst-client --session -p 0 skip 1000 # time in ms
gst-client --session -p 0 seek 0    # go to start of video
</pre>

Adjust playback speed

<pre>
gst-client --session -p 0 speed 1.5 # fast forward
gst-client --session -p 0 speed 0.5 # slow motion
gst-client --session -p 0 speed 1   # normal
</pre>

Change which file is being played using the existing pipeline

<pre>
gst-client --session -p 0 ready
gst-client --session -p 0 set fsrc location string /opt/media/davincieffect.mp3
gst-client --session -p 0 play
</pre>

Destroy the pipeline

<pre>
gst-client --session -p 0 destroy
</pre>

== Common Problems ==

=== The name ... was not provided by any .service files ===

The gstd streaming media server daemon is not running.

=== Oops: Failed to connect to socket /var/run/dbus/system_bus_socket: No such file or directory ===

Miss to run dbus-daemon --system

=== Failed to start message bus: Could not get UID and GID for username "messagebus" ===

dbus-1.xx needs to be recompiled and installed
