# About

TODO: fill in

# Launch

The launch file for recording is located in `launch/record.launch`

You can specific what topics to record and the data location. You can also programatically set these after launching the logger class by publishing to the correct `c6_task_topic`. This allows you to change data storage location and sets the topics you wish to record on the fly.

To start recording, you have to publish "True" or "False" to the `logger_flag_topic` that can be changed in the launch file to whatever topic name you'd like.