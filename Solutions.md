### Solution to mysql going down
https://bugzilla.redhat.com/show_bug.cgi?id=1085282

1. Set the OPENSHIFT_MYSQL_AIO=0 for mysql cart
`rhc env-set OPENSHIFT_MYSQL_AIO=0 -a fieldrent`

2. Restart the mysql-5.5
`rhc cartridge restart mysql-5 -a fieldrent`

3. SSH into this app
`rhc ssh fieldrent`

`mysql`

`mysql> show variables where Variable_name = 'innodb_use_native_aio';`

#### Solution to database reconnect

http://stackoverflow.com/a/31224434/2228536

http://blog.netgloo.com/2015/07/09/spring-boot-communications-link-failure-with-mysql-and-hibernate/