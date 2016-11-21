# Paths

The general scheme is `led/{sys_name}/show/{show_name}\{command}`  
The MQTT controller listens for the commands `start` and `stop` for all shows. Any other commands (all except for `start` and `stop`) are up to the individual lightshow.