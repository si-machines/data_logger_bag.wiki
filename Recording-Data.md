# About

While it is possible to record rosbag files using the C++ and Python API, I found it cumbersome to use the API as well as be confident that I was not losing messages, etc. The rosbag command line tools have been developed and used for a very long time and so I wrote a quick script that uses python to call and kill processes when triggered. 

This tool is most useful for data logging (as the package name suggests). For more fine-tuned message recording, etc. I would not recommend using this package. The package is intended to capture a lot of data on several topics running at the full hz.

# Launch

The launch file for starting the data logger can be found in `launch/record.launch`. This launch file calls a single node `logger.py` that facilitates starting and stopping recording.

Within the launch file there are several rosparams that can be set to specify what topics to record and the data location. You can also programatically set these after launching the logger class by publishing to the correct `c6_task_topic`. This allows you to change data storage location and sets the topics you wish to record on the fly.

## Parameters


# Start Recording
To start recording, you have to publish "True" or "False" to the `logger_flag_topic` that can be changed in the launch file to whatever topic name you'd like.