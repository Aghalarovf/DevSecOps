# Signals
```powershell
Siqnal	Nömrə	Davranış
SIGTERM	15	Prosesdən nəzakətlə bağlanmasını xahiş edir
SIGKILL	9	Kernel prosesi dərhal məhv edir
SIGHUP	1	Çox vaxt konfiqurasiyanı yenidən oxutmaq üçün (nginx -s reload kimi)
SIGINT	2	Ctrl+C
```

# Cheet Sheet
```powershell
Məqsəd	Komanda
Proses axtar	ps aux | grep X, pgrep -a X
Canlı monitorinq	top, htop
Səliqəli dayandır	kill -15 PID
Məcburi dayandır	kill -9 PID (son çarə)
Sessiya bağlansa da işləsin	nohup cmd &
RAM vəziyyəti	free -h → available
Sistem yükü	uptime (nüvə sayı ilə müqayisə et)
I/O problemi	vmstat (wa), iostat -x
Disk dolu?	df -h
Inode dolu?	df -i
Hansı qovluq böyükdür	du -sh * | sort -h
Diskləri gör	lsblk
Daimi mount	/etc/fstab + mount -a ilə yoxla
```
