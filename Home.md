Welcome to the datathon25 wiki!

1. Cluster log in

Log in and change the password:

In order to change the password of the datathon accounts the end users
should log on to tails.cs.ucl.ac.uk and run the command
passwd

they will be prompted for their old password followed by the new
password twice.

They should then log on to one of the login nodes and run the command

/share/apps/changepassword/change-password

They will be prompted for their old password (meaning the original
password, not the new one they have just set on tails) twice. Followed
by the new password twice.

The changes will take some time to propagate, but we can force the
change through if the account is needed immediately.

The datathon accounts are not limited to using just gamble as a logon
node.  They can use any of the node, and it may be better to direct
them to an emptier node like pryor.

The datathon accounts will automatically submit to the datathon
project.  If anyone wants to use their own account for datathon work I
will need to add their account to the datathon project and  they will
need to manually specify that project with the scheduler directive

#$ -P dthonprj25

2. HPCC cluster
3. Datasets