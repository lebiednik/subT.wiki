The individual Raspberry Pis were set up using the following commands.

`sudo apt install vim iperf ansible openssh-server -y`
`sudo vim /etc/hostname`
Edit hostname of pi
`sudo vim /etc/hosts`
Edit hostname of localhost
`sudo vim /etc/rc.local`
Before `exit 0` enter the following lines
`# Run iperf server in the background`
`iperf -s -D`

startup the Pi in CLI
`sudo systemctl set-default multi-user.target`