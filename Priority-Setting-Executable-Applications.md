Setting priority for executable applications in Raspberry Pi, or any Linux system, is typically done using a scheduling mechanism that allows you to adjust the priority of processes. In Linux, this is achieved through the use of the "nice" command and tools like "chrt" (change real-time attributes) to manage process priorities. You can create a chart or table to organize the priorities of your executable applications. Here's how to do it:    

- Understand Priority Levels:   

In Linux, process priorities are managed through the "nice" value and real-time scheduling policies. The priority levels range from -20 (highest priority) to 19 (lowest priority) for the "nice" value. Real-time priorities are in the range of 1 to 99, with a lower value indicating higher priority.    

- Identify Your Executable Applications:   

Make a list of the executable applications or processes you want to manage and prioritize.   

- Determine Priorities:   

Decide on the priority level for each application. You can use the nice value for applications that don't require real-time performance and real-time priorities for applications that need strict timing requirements.   

- Create a Chart:   

You can create a chart or table in a text editor or spreadsheet software to organize the priorities. Here's an example of what it might look like:   

```
+-----------------------------------------+
| Application     | Priority (nice/RT)  |
+-----------------------------------------+
| App1            | -10 (nice)          |
| App2            | 80 (real-time)      |
| App3            | 0 (nice)            |
+-----------------------------------------+
```
In this example, "App1" has a nice value of -10, "App2" has a real-time priority of 80, and "App3" has a nice value of 0.    

- Set Priorities:   

Use the "nice" command for non-real-time applications and the "chrt" command for real-time applications to set their priorities based on your chart. For example:   
```
# Set nice value for non-real-time application
nice -n -10 ./App1

# Set real-time priority for real-time application
chrt --rr 80 ./App2

# Set nice value for another non-real-time application
nice -n 0 ./App3
```
The exact command and method for setting priorities may vary depending on your specific use case, but the chart helps you keep track of what you've assigned to each application.   

- Monitoring and Adjusting

After setting priorities, you can monitor the system using tools like "top" or "htop" to ensure that the priorities are being applied as expected. You may need to adjust priorities if you notice issues or if your application requirements change.    

Keep in mind that setting real-time priorities should be done with caution, as it can impact the overall system's stability. Misconfigured real-time priorities can lead to system instability and even kernel panics, so it's crucial to thoroughly understand your application's requirements and how your system responds to different priority settings.    