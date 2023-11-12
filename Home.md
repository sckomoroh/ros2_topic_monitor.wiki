This is ROS2 tool for the real-time monitor the ROS2 messages.

**Note:** Not all messages can be monitored by this tools, as example /tf_static

You can inspect all existed topic on the Inspect tab and pass it into Analyze (by context-menu) to view what fields are present in the message. You can choose any field and pass it to the Monitor tab (by context-menu) to start monitorig value.

You can also to add the topic to monitor by hand with input the approperiate monitor value string.

Moitor value string has next format: /<TOPIC_NAME>.<FIELD_1>.<SUB_FIELD_1>
So using this format you can monitor the specific field or a whole message
