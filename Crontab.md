# Crontab

[Cron](https://www.raspberrypi.org/documentation/linux/usage/cron.md) is a tool for configuring scheduled tasks on Unix systems. It is used to schedule commands or scripts to run periodically and at fixed intervals. Tasks range from backing up the user’s home folders every day at midnight, to logging CPU information every hour.

Since editing rc.local have problem with the latest [Raspbian Stretch](https://www.raspberrypi.org/blog/raspbian-stretch/), you can considering [Cron](https://www.raspberrypi.org/documentation/linux/usage/cron.md) to auto run your script on [Raspberry Pi](https://www.cytron.io/c-442-raspberry/c-445-main-board).

De <[https://tutorial.cytron.io/2018/07/11/auto-run-raspberry-pi-script-cron/](https://tutorial.cytron.io/2018/07/11/auto-run-raspberry-pi-script-cron/)>

## Editing Crontab

Run crontab with the -e flag to edit the cron table:

```bash
crontab -e
```

### Select an editor

The first time you run crontab you’ll be prompted to select an editor; if you are not sure which one to use, choose nano by pressing Enter.

### Run a task on reboot

To run a command every time the Raspberry Pi starts up, write @reboot. For example:

```bash
@reboot python /home/pi/myscript.py
```

This will run your Python script every time the Raspberry Pi reboots. If you want your command to be run in the background while the Raspberry Pi continues starting up, add a space and & at the end of the line, like this:

```bash
@reboot python /home/pi/myscript.py &
```

De <[https://tutorial.cytron.io/2018/07/11/auto-run-raspberry-pi-script-cron/](https://tutorial.cytron.io/2018/07/11/auto-run-raspberry-pi-script-cron/)>