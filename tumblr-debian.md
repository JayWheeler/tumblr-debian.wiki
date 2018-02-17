## tumblr-debian  
  
### Overview  
____ 
**tumblr** is a _bash_ script designed to download the complete **image** gallery attached to a single, or multiple, **tumblr** blog(s).  The script currently resides in a _Debian 9_ **Docker** image, but will be transported to _Alpine Linux 3.7_ when issues with **wget** on _Alpine Linux_ are resolved (or _wget_ gets replaced with something that is more robust, and I have the time to explore/implement it).  
  
The current version of **tumblr** will only download image files (_gif_, _jpeg_, _png_, ...).  The is due to the original design specification.  Download of _audio_, _video_ and _text_ will be added in the near future.  
  
____  
## Quick Start  

 #### 1. Make a sub-directory in your home directory (/home/<user-name>): ####  
____  
    mkdir -p ${HOME}/tumblr/{new,lists}  
____  
 #### 2. Create a sample catalog file. #### 
Add the following lines to a file named _${HOME}/tumblr/lists/sample_ :  

    breathtakinglandscapes
    wallpaperblog
  
____  
 #### 3. Run the following to test command-line input (cli) mode: ####  
____  
    docker run --rm \
               -it \
               -v ${HOME}/tumblr/lists:/tumblr-lists \
               -v ${HOME}/tumblr/new:/tumblr-target \
               --name=tumblr \
           tumblr:debian-latest tumblr sample  
____  
 #### 4. Check operation: ####
The contents of _${HOME}/tumblr/new_ will contain 2 sub-directories named _breathtakinglandscapes_ and _wallpaperblog_, each containing the image contents of the respective tumblr blogs.  
____  
 #### 5. Run the following to test environment-variable (env) mode: ####  
____  
    docker run --rm \
               -it \
               -v ${HOME}/tumblr/lists:/tumblr-lists \
               -v ${HOME}/tumblr/new:/tumblr-target \
               -e TUMBLR_CAT=sample \
               --name=tumblr \
           tumblr:debian-latest  
____  
 #### 6. Run the following to test script mode: ####  
____  
    docker run --rm \
               -it \
               -v ${HOME}/tumblr/lists:/tumblr-lists \
               -v ${HOME}/tumblr/new:/tumblr-target \
               --name=tumblr \
           tumblr:debian-latest /bin/bash  
____  
When the **#** prompt appears, enter the following command  
____  
    tumblr sample  
____  
After the program exits, exit the container by entering the following:  
____  
    exit  
____  
## Options
 All options are _CASE_ sensitive, and, of course, _OPTIONAL_ (unless otherwise indicated).

There are 3 types of command-line options:
  - Docker run-time options (or flags)
  - Mount-point (or Volume) Options
  - Environment Options

---------------------
### Docker Options

 #### -e Set Environment Variable
  sets a (container) environment value.
    For example,  -e SVN_USER=jay

 #### -v Volume mount-point
  mounts an external (docker host) directory to an internal (container) directory.  Any
  changes to the internal directory are recorded in the external directory.
    For example,  -v /home/my/svn:/svn

 #### --name Set container run-time name
  Creates a name to reference the container by.
    For example,  --name=apache-svn

---------------------
### Volume (Mount-Point) Options

  #### /tumblr-lists  (required)  
The path to the external (docker host) folder containing catalogs.  
   
**Note** - if the **/tumblr-target** mountpoint is not provided, downloaded images will be stored in the _internal directory_ with the same name.  In this event, files in **/tumblr-target** will **NOT BE SAVED** if the container is deleted!
____  
  #### /tumblr-target  (optional)  
The path to the external (docker host) folder store the downloaded images.  
  
***Note** - if the **/tumblr-target** mountpoint is not provided, downloaded images will be stored in the _internal directory_ with the same name.  In this event, files in **/tumblr-target** will **NOT BE SAVED** if the container is deleted!

---------------------
### Environment Options
 #### SVN_REPO  
     The name of the repository to create, if it does not exist.
 #### SVN_USER  
     The user name to ADD to the auth-file (REQUIRES SVN_PASS)
 #### SVN_PASS  
     The user password to ADD to the auth-file (REQUIRES SVN_USER)
 #### SVN_HTML  
     The path to the folder containing an index.html 
      file to display if the server is accessed directly
      (http://localhost).


  
  
  
