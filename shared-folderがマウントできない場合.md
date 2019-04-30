1. linux-headersをaptでインストールする(ex: `sudo apt install linux-headers-4.9.0-9-amd64`)
2. vboxの再生成(ex: `sudo /opt/VBoxGuestAdditions-5.2.22/init/vboxadd setup`)

参考までに、`systemctl list-units`などで`vboxadd.service`が死んでいるか確認したりも出来る。