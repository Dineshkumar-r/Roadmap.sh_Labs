# Server stats script
```
#!/bin/bash
#Total CPU usage
echo "CPU USAGE!"

top -b -n 1 # b- batch mode, -n no.of iterations

#Total memory usage (Free vs Used including percentage)
echo "MEMORY USAGE!"

free -h

#Total disk usage (Free vs Used including percentage)
echo "DISH USAGE!"

df -h
#Top 5 processes by CPU usage
echo "top 5 process by CPU!"

ps aux --sort=-%cpu | head -n 5

#Top 5 processes by memory usage
echo "top 5 process by memory!"

ps aux --sort=-%mem | head -n 5
```