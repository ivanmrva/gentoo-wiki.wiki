# Fix slow Wifi

1. Edit vim `/etc/nsswitch.conf` as follows:
   * Replace `hosts:      mymachines resolve [!UNAVAIL=return] files myhostname DNS` with `hosts:      files dns`

