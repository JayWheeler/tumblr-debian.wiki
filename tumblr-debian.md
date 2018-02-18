## tumblr-debian  
____  
New Version: **0.3.0** (**latest**). _2018-02-17_.  
Stable Version: **0.3.0**
_____________________

### Overview  
____ 
**tumblr** is a _bash_ script designed to download the complete **image** gallery attached to a single, or multiple, **tumblr** blog(s).  The script currently resides in a _Debian 9_ **Docker** image, but will be transported to _Alpine Linux 3.7_ when issues with **wget** on _Alpine Linux_ are resolved (or _wget_ gets replaced with something that is more robust), and I have the time to explore/implement it.  
  
The current version of **tumblr** will only download image files (_gif_, _jpeg_, _png_, ...).  The is due to the original design specification.  Download of _audio_, _video_ and _text_ will be added in the near future.  
  
____  
## Quick Start  
In the following set of instructions, the following are assumed:
  - _user-name_ is the name of the docker container user (the person who started the container);
  - the **tumblr** folder is located in the user's home directory (${HOME});
  - the **tumblr** folder contains 2 sub-folders _new_ and _lists_;
  - in step 2 (below), the contents can be any **tumblr** blog name(s);  the names shown were chosen at random.

 #### 1. Make a sub-directory in your home directory (_/home/user-name_): ####  

    mkdir -p ${HOME}/tumblr/{new,lists}  
  
 #### 2. Create a sample catalog file. #### 
Add the following lines to a file named _${HOME}/tumblr/lists/sample_ :  

    breathtakinglandscapes
    wallpaperblog  

 #### 3. Run the following to test _command-line input_ (cli) mode: ####  

    docker run --rm \
               -it \
               -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}/tumblr/lists:/tumblr-lists \
               -v ${HOME}/tumblr/new:/tumblr-target \
               --name=tumblr \
           jaywheeler/tumblr:debian-latest tumblr sample  

 #### 4. Check operation: ####
The contents of _${HOME}/tumblr/new_ will contain 2 sub-directories named _breathtakinglandscapes_ and _wallpaperblog_, each containing the image contents of the respective tumblr blogs.  

 #### 5. Run the following to test _environment-variable_ (env) mode: ####  

    docker run --rm \
               -it \
               -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}/tumblr/lists:/tumblr-lists \
               -v ${HOME}/tumblr/new:/tumblr-target \
               -e TUMBLR_CAT=sample \
               --name=tumblr \
           jaywheeler/tumblr:debian-latest  

 #### 6. Run the following to test _script_ mode: ####  

    docker run --rm \
               -it \
               -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}/tumblr/lists:/tumblr-lists \
               -v ${HOME}/tumblr/new:/tumblr-target \
               --name=tumblr \
           jaywheeler/tumblr:debian-latest /bin/bash  

When the **#** prompt appears, enter the following command  

    tumblr sample  

After the program exits, exit the container by entering the following:  

    exit  
____
## Options
 All options are _CASE_ sensitive and, of course, _OPTIONAL_, unless otherwise indicated.

There are 3 types of command-line options:
  - Docker run-time options (or flags)
  - Mount-point (or Volume) Options
  - Environment Options

---------------------
### Docker Options

 #### -e Set Environment Variable
Sets the value of a (container) environment variable.  For example,

    -e LMSOPT_QUIET=1  
  
 #### -v Volume mount-point
 Mounts an external (docker host) directory to an internal (container) directory.  Any changes to the internal directory are recorded in the external directory.  For example,  

    -v ${HOME}/tumblr/target:/tumblr-target

 #### --name Set container run-time name  
 Creates a name to reference the container by.  For example,  

    --name=tumblr  

---------------------
### Volume (Mount-Point) Options

  #### /tumblr-lists  (required)  
Maps the _internal_ **/tumblr-lists** path name to the _external_ (docker host) folder where catalog files, such as **sample** in the examples above, are located.  For example,  

    -v ${home}/tumblr/lists:/tumblr-lists  
   
**Note** - if the **/tumblr-lists** mountpoint is not provided, only single-file downloads will be allowed, unless the catalog file(s) are deposited in the container's **/tumbler-lists** folder using the **shell** mode of **tumblr**.  However, files in **/tumblr-lists** will **NOT BE SAVED** if the container is deleted (so don't use the --rm option)!
____  
  #### /tumblr-target  (optional)  
Maps the _internal_ **/tumblr_target** path to the _external_ (docker host) folder to store the downloaded images.  For example,  

    -v ${home}/tumblr/new:/tumblr-target  
   
***Note** - if the **/tumblr-target** mountpoint is not provided, downloaded images will be stored in the _internal directory_ with the same name.  In this event, files in **/tumblr-target** will **NOT BE SAVED** if the container is deleted (so don't use the --rm option)!

____  
 #### Timezone
Using the same timezone setting as the _docker host_ keeps the creation time for files created by **tumblr** and accessed under the _docker host_ sane.  The easiest way to synchronize the container's time to the docker host's time is to pass the host's _localtime_ settings to the container as a mounted volume:

    -v /etc/localhost:/etc/localhost:ro

---------------------
### Environment
 #### TUMBLR_CAT  (optional)
Set to the name of the **tumblr** blog or catalog to download.  **NOTE:** This setting will be ignored if a blog name or catalog is provided on the command line.  

    -e TUMBLR_CAT=wallpaperblog  

 #### LMSOPT_QUIET  
Normally set to **0**. Set this variable to **non-zero** to disable all **tumblr** console output (except for un-recoverable errors).  

    -e LMSOPT_QUIET=1  

---------------------
### Aborting a Download

Pressing a **CTRL-C** during a download will generate the following output  

    *** Init system aborted.  

---------------------
### Exiting the Interactive Shell

The interactive shell may be exited by entering **exit** at the _bash_ prompt, or running the following command from the docker host running the container  

    docker stop tumblr   

The following messages will be output:  

    exit
    Shut down

____  
#### Extras
The scripts referred to in the **Quick Start** section are available in the /usr/local/bin directory _inside_ the **tumblr** container.  Follow these steps to make them available as templates to be configured and used to start the **tumblr** container.  **Note:**  in these steps, the files will be copied to the user's bin directory (**${HOME}/bin**).

 #### 1. Start the tumblr container in shell mode: ####  

    docker run --rm \
               -it \
               -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}/bin:/tumblr-bin \
               --name=tumblrbin \
           jaywheeler/tumblr:debian-latest /bin/bash  

 #### 2. Copy the files:  

    cp /usr/local/bin/tumblr-run* /tumblr-bin

 #### 3. Exit the container:

    exit

 #### 4. The copied files should be available in the user's bin directory:

    ls -la ~/bin

 #### 5. Configure the containers as needed.

____
  
  
