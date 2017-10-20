# Install Compiled OpenCV on Freshly Installed Raspbian-Stretch

* Download the necessary file [from this link](https://github.com/manashmndl/FabLabRpiWorkshop2017/releases/download/1.0.0/CV.tar.gz) directly to Raspberry pi
* Unzip it using `sudo tar -xzf CV.tar.gz` this command. 
* A new folder will be created named `CompiledOpenCV`. 
* Copy and replace the `.bashrc` and `.profile` files from `CompiledOpenCV/home/pi/`. 
 * If the two files are not visible then enter this shortcut <kbd>Ctrl+H</kbd>  to view hidden files.
* Go to your `/usr/local` directory then remove everything. To remove all of the files and directory, enter the command
`sudo rm -rf /usr/local/*` 
* After deletion process, copy the files and folders from `CompiledOpenCV/usr/local` and paste it on `/usr/local` directory.
* Now install this package before proceeding by entering the command.
`sudo apt-get install -y libjasper-dev`
* Now to create a virtual environment follow the next procedures. Enter these commands, 
```bash
export WORKON_HOME=$HOME/.virtualenvs
source /usr/local/bin/virtualenvwrapper.sh
```
* Create a virtual environment named `cv` by this command `mkvirtualenv cv -p python3`
* Creating a symlink is required before using the compiled opencv library. To do that, enter these commands, 

```bash
cd ~/.virtualenvs/cv/lib/python3.5/site-packages/
ln -s /usr/local/lib/python3.5/site-packages/cv2.so cv2.so
```

* To use OpenCV, numpy is required. To start the environment enter this command `startcv`. Now this `(cv)` will appear before the prompts. That means the environment is ready to be used. 
* Simply enter `pip install numpy` to install the latest version of numpy. Around 15-20 minutes might be needed for the installation.


Note: This OpenCV is the latest version (3.3.0) and works on Python 3.5.2 with virtual environment `cv`
