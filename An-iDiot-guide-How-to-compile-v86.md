## Dear people, who want embded version, but don't actually know how to do this

# **Step One**
Things you need:
* A Linux PC (Can also be a virtual machine) - best Ubuntu, use Live USB or search on the internet for 'how 
to install Ubuntu in VMware'
* Java installed on the system (open terminal and type _sudo apt install default-jdk_, next type in your 
password)
* Node.js installed on the system (check step zero here: https://nodesource.com/blog/installing-node-js- 
tutorial-ubuntu/)
* Git installed on the system
     
# **Step two**
Open terminal and get the main repository:
`git clone https://github.com/copy/v86.git && cd v86`

# **Step three**
Don't close the terminal and download the required compiler:
`wget -P closure-compiler https://dl.google.com/closure-compiler/compiler-latest.zip
unzip -d closure-compiler closure-compiler/compiler-latest.zip *.jar`
Download the OS's images too!
`wget -P images/ https://copy.sh/v86/images/{linux.iso,linux3.iso,kolibri.img,windows101.img,os8.dsk,freedos722.img,openbsd.img}`

# **Step four**
Build the file
`make build/libv86.js`
When asked for replacing a file, type in y and press Enter

## Here you have it! For usage check the [API](https://github.com/copy/v86/blob/master/docs/api.md)
