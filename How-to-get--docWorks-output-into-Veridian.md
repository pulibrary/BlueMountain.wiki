# Ingesting METS/ALTO from DDD
1. Create a tarball of the delivery in diglibdata1/ddd/bluemountain/deliveries.  This tarball is the backup of exactly what DDD delivered. You're going to be moving files into different places next, so you want to be able to get back to the original delivery state.

# Ingesting Locally-Produced METS/ALTO
Step 1: Copy output files from lib-docworks1 to diglibdata1 (Isilon).

One method: mount ddd@diglibdata1.princeton.edu on one of the docWorks workstations, then copy from lib-docworks1/OUT.

Then rsync them to the bluemountain/ partition:
  rsync the astore/
  rsync the pstore/

Step 2: Merge metadata into GitHub tree.  You will probably have to convert all the DOS CR/LFs to Unix CRs; use the dos2unix in Linux:

- find . -type f -exec dos2unix {} +
- git branch localnew
- git checkout localnew
- (get the stuff in there, probably using rsync)
- git add --all .
- git commit
- git push -u origin localnew

Then, on libserv14, as dlconsulting user:
- git pull
- git checkout localnew

Step 3: Prepare for ingest on libserv14

-  Update the git repository (do this as the dlconsulting user)
-  Copy astore files from diglibdata1/bluemountain/astore to /usr/share/Bluemountain.  Must do this as root and then change permissions.  For example,
cd /usr/share/BlueMountain/astore/periodicals/
[root@libserv14 periodicals]# rsync -avz /mnt/ddd/bluemountain/deliveries/batch05/Niederrheinische_Musik-Zeitung/astore/periodicals/bmtnabi .




