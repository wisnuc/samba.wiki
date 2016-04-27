###samba-4.4.0 Version
Eequirement  
```
sudo apt-get install python-dev libgnutls-dev libacl1-dev libldap2-dev
```
Configure
```
./configure --prefix=/usr --sysconfdir=/etc --localstatedir=/var --with-piddir=/run/samba --with-pammodulesdir=/lib/security --without-systemd --enable-fhs --without-ads --without-ldap --disable-cups --disable-iprint --without-acl-support --without-dmapi --without-libarchive --without-cluster-support --without-regedit --without-fake-kaserver --disable-glusterfs --disable-fault-handling --without-lttng --without-ad-dc --nopyc --nopyo
```
Build
```
make
```
Install
```
make DESTDIR=/some-dir/ install
```
tar
```
cd /some-dir
tar zcf samba.tar.gz *
```
smb.conf  
```
[global]
   vfs object = my_notify
   ...
```
