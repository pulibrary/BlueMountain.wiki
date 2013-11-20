Step 1: Copy output files from lib-docworks1 to diglibdata1 (Isilon).

One method: mount ddd@diglibdata1.princeton.edu on one of the docWorks workstations, then copy from lib-docworks1/OUT.

Then rsync them to the bluemountain/ partition:
  rsync the astore/
  rsync the pstore/

Step 2: Merge metadata into GitHub tree.  You will probably have to convert all the DOS CR/LFs to Unix CRs; use the dos2unix in Linux:

find . -type f -exec dos2unix {} +

Step 3: Prepare for ingest on libserv14
  Update the git repository (do this as the dlconsulting user)
  Copy astore files from diglibdata1/bluemountain/astore to /usr/share/Bluemountain



