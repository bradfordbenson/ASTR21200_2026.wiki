[Jupyter notebooks](https://jupyter.org/) are a great way to keep code organized and documented. Notebooks have individual cells, which can be in the kernel language (in this case, python), or in markdown (the language also used by github). A single cell can be run by hitting command-enter or shift-enter (the latter automatically advances to the next cell). A cheat-sheet for Markdown syntax can be found [here](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet). Note that markdown cells support LaTeX equations. 

### Google Collab

[Google Collab](https://research.google.com/colaboratory/) lets you run python code (in notebook format) on Google's computers. This means that there is no need for you to install python on your own computer. It also makes it easy to share your notebook with others through Google Drive and/or Github, and thus to work collaboratively on code. Also, if you need a particular python package for your project, it is often easier to ``install'' it on Google Colab than your own computer.  So for new users in particular, Google Collab is probably the easiest way to start writing, running, and sharing Jupyter notebooks.  

### Anaconda

To be able to run a Jupyter notebook on your laptop computer, it will probably be easiest to install Anaconda.  Anaconda is a binary distribution provided by one of the leading scientific python commercial developers. It comes with a large library of modules including the complete scientific python stack, is free to academic users, and is becoming the most widely recommended Python version for scientific work. 
 
https://docs.anaconda.com/anaconda/install/

### Running Jupyter from your Laptop

Once Jupyter is installed on your computer, to start jupyter, type

`jupyter notebook`

on your command line. This will open a browser window, from which you can navigate to the notebook of choice.

To exit jupyter, hit ctrl-c twice in the terminal from which you started it. Not doing so will slow down the computer you're running on.

On unix computers, jupyter sometimes only works with chrome, so you need to start it with

`jupyter notebook --browser="google-chrome"`

### Running jupyter remotely

Running jupyter remotely from your own laptop can be quite slow. In this case, you can speed things up significantly by running it remotely, but the browser locally:

**Requirements**

Jupyter notebook installed in both the local_host and remote_host

**Procedure**

1. Login to the remote host: 
`local_host$ ssh -L localhost:8888:localhost:8889 usernm@remote_host`

If you get a message such as cannot listen to port: 8888, you can choose a different port number.

2. `cd` to the Directory where you have want to create your .ipynb files and start Jupyter notebook at port 8889 on remote host without a browser:

`remote_host$ jupyter notebook --no-browser --port=8889`

3. Go to a browser in the local machine and in the address bar type:

`localhost:8888/`

4. If a token is requested then copy the token from the URL printed by the Jupyter notebook call in the terminal. You can also use the following command to view the tokens currently open:

In a separate session of ssh type:

`remote_host$ jupyter notebook list`

This should give an output like:

`Currently running servers:`

`http://localhost:8889/?token=fccb1b2c8b7157de14466993c5d374c2933f6a4a3e284c53`

Copy and paste the token. You should be able to run jupyter notebook faster and on the local browser without window forwarding.

**Side effects**

Once a port is assigned to remote_host it is no longer available to the local_host. So in the above example port 8888 is now binded to the remote host. This means that a local jupyter notebook cannot be started with the same port which also happens to be the default port.

Hence the following command may not work on the local machine:

`local_host$ jupyter notebook `

The workaround is very similar to the example above i.e. using a different port available.

`local_host$ jupyter notebook port=8889`

Currently, the only way I know to reset all ports is to reboot the local machine.