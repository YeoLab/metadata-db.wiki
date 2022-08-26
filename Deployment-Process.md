## Activate virtual env in metadata-db dir:
* specifically for kat: `source myvenv/bin/activate`
## Setup (only need to do this once in the beginning):
* `eb init`
* type n when asked if you wish to continue with CodeCommit
## Deploy! 
* `eb deploy metadatadb-env` you can add `--staged` at the end if you want to deploy branch you are testing, otherwise it will deploy master


