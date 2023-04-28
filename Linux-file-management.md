## see total of dirs disk space 

sudo du -csh /xfs/docker/ 2> >(grep -v 'cannot')

## Untar archive

tar –xvzf documents.tar.gz