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

xxx
  
  
  
