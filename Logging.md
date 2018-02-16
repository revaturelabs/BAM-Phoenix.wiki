Logging for BAM makes use of three technologies: Log4j, AOP, and Splunk.

Log4j's configuration is log4j2-spring.xml and it can be found in the src/main/resources folder. Log4j will output to a log file and the console, with each displaying events in a different format. Logs output to the file are displayed as JSON to be parsed in Splunk. The current rollover policy is set to create new logs if the current reaches 10MB in size, up to 20 times a day. It will also delete older logs if the directory reaches 2GB in size, or if the old logs are over 60 days old.

Log events are recorded using AOP, handled by the ServiceAndControllerLogger class under the logging package. Pointcut expressions are set to capture method calls from the controller and service methods. The advices will record events to the log file.

Splunk will watch the log directory to collect and display the application log. Splunk is accessible on port 8000 on the application's live url. 
