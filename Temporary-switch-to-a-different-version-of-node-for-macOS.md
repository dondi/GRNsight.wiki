## Steps to make a temporary switch to a different version of node for macOS:
GRNsight may need to run on a different version of node than is used for your other projects. Follow these instructions to make a temporary switch to a different version of node.

1. Install the older version using brew: 

    `brew install node@version`

2. After the installation, check your terminal at the end, and find this line `If you need to have node@version first in your PATH, run:`, then copy the echo path

    `echo 'path to copy' >> ~/.zshrc`

3. Save the command somewhere that whenever you need to change the version, you can use this command. 

4. Run that command 

     `export PATH="your path to node@version"`

* _Notes: This is a temporary set up, so whenever you close the terminal window, it will be set back to your original node version_