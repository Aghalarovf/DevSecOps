# Cheet Sheet
```
systemctl status nginx       # vəziyyət
sudo systemctl start nginx   # başlat
sudo systemctl stop nginx    # dayandır
sudo systemctl restart nginx # dayandır + yenidən başlat
sudo systemctl reload nginx  # prosesi öldürmədən konfiqurasiyanı yenidən oxut
sudo systemctl enable nginx  # boot-da avtomatik başlasın
sudo systemctl disable nginx # boot-da başlamasın

systemctl is-active nginx          # active / inactive (script-lər üçün)
systemctl is-enabled nginx
systemctl list-units --type=service              # işləyən servislər
systemctl list-units --type=service --state=failed   # çöküb dayanmışlar
systemctl --failed                 # eyni şey, qısa yazılış
systemctl cat nginx                # unit faylının məzmunu
```
