# Datetime

## Set System Time

taken from [here](https://www.garron.me/en/linux/set-time-date-timezone-ntp-linux-shell-gnome-command-line.html)

```
# set timezone
cp /usr/share/zoneinfo/Israel /etc/localtime

# set system time
date -s "03 MAR 2019 23:33:00"

# set hardware clock
hwclock --set --date="2019-03-03 23:30:00" --localtime

```
