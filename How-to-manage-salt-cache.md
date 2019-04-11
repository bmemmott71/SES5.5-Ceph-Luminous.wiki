Salt has a tendency to quickly fill up the /var/cache/salt/master/jobs directory

How to resolve:
Used/Free inode information:
df -i

Diskspace Used/Free information:
df –h

Stop salt-master service:
systemctl stop salt-master

How to reduce the size of the default job cache:
see: https://docs.saltstack.com/en/latest/topics/jobs/job_cache.html

vi /etc/salt/master
job_cache: False
keep_jobs: 1

Verify config file with out # lines:
cat /etc/salt/master | grep -E "^[^#]"

How to clear salt-master cache:
rm -rfv /var/cache/salt/master/jobs/*

Count # of sub-directories:
watch "ls -al /var/cache/salt/master/jobs/ | wc -l"

Count # of sub-directories & Jobs:
find /var/cache/salt/master/jobs/ -name "*" | wc -l

Count # of sub-directories & Jobs newer that 24 hours ago:
find /var/cache/salt/master/jobs/ -newermt "-24 hours" -print | wc -l

How to change ownership of files/directories to salt:salt:
chown -R salt:salt /var/cache/salt/master/jobs/*
find /var/cache/salt/master/jobs -group root -name "*"

How to find the location of a specific jid file:
grep -rl "20180815105907537742" /var/cache/salt/master/jobs

How to find directories/files owned by root:
ls -lhR /var/cache/salt/master/jobs | grep root | wc -l
find /var/cache/salt/master/jobs -uid 0 | wc -l
find /var/cache/salt/master/jobs -uid 0 | while read fname; do ls -l $fname; done
Note this is a bug "https://bugzilla.suse.com/show_bug.cgi?id=1061758". Stage.2-5 will cause root ownership instead of salt ownership. 

Start salt-master service:
systemctl start salt-master
