yum install samba samba-client samba-common -y

nano /etc/samba/smb.conf

mkdir -p /samba/anonymous

systemctl enable smb.service

systemctl enable nmb.service

systemctl restart smb.service

systemctl restart nmb.service

firewall-cmd --permanent --zone=public --add-service=samba

firewall-cmd --reload

chmod -R 0755 anonymous/

chown -R nobody:nobody anonymous/

chcon -t samba_share_t anonymous/
