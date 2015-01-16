Welcome to SJdownloader build instructions for Linux.  

# Walkthrough
1. [Build requirements] (#build-requirements)
2. [Getting the source] (#getting-the-source)
3. [Create executable] (#create-executable)
4. [Configure into system] (#configure-into-system)
5. [Add to start menu] (#add-to-start-menu)
6. [Support] (#support)

## Build requirements
You will need pyinstaller for creating executables and wxpython for source compilation.  
* Pyinstaller:
The current version of pyinstaller has some problems in bundling wx with executable in Linux. You can read about this issue [here] (https://github.com/pyinstaller/pyinstaller/pull/81). So you have to install pyinstaller-2.1.1-dev i.e. the development release. Do the following to get the development release:  
  * Get the [source archive] (https://github.com/pyinstaller/pyinstaller/archive/develop.zip).  
  or  

        :~$ git clone https://github.com/pyinstaller/pyinstaller.git  
  * Move the pyinstaller directory to /usr/lib/pythonXX/dist-packages/
  * run <code>sudo python setup.py install</code>
It is ready to use now.

* wxpython:  

        :~$ sudo apt-get install python-wxgtk2.8 python-wxtools wx2.8-i18n libwxgtk2.8-dev libgtk2.0-dev

## Getting the source
Get the source by either of following ways:  
* Clone the repository.  

        :~$ git clone https://github.com/swati-jaiswal/SJdownloader.git  
* Download the source from [here] (https://github.com/swati-jaiswal/SJdownloader/releases/download/v1.0.0/SJdownloader-1.0.0.zip) and extract the archive.  

In both cases you get a source directory named sjdownloader and some text files.

##  Create executable
Open the command prompt and type following commands:  

    :~$ cd /path/to/source
    :~$ pyi-makespec --noconsole --icon=sjdownloader/Icons/Logo.ico --onedir sjdownloader/SJdownloader.py  

You will get a file named SJdownloader.spec in the current directory.  
Now modify the spec file, add the following after the call to Analyse, it should look like:  

        # -*- mode: python -*-  
        
        block_cipher = None  
        
        a = Analysis(['sjdownloader/SJdownloader.py'],  
                     pathex=['/home/dc-19/Desktop/sjdl'],  
                     hiddenimports=[],  
                     hookspath=None,  
                     runtime_hooks=None,  
                     excludes=None,  
                     cipher=block_cipher)  
        #----------------------------Add these lines here-----------------------------------
        images = Tree('sjdownloader/Icons', prefix='Icons')  
        configs = Tree('sjdownloader/config', prefix='config')  
        texts = [('README.txt','README.txt','DATA'), ('LICENSE.txt', 'LICENSE.txt', 'DATA')]  

Next, in call to COLLECT, add three following lines, it should look like:  

    coll = COLLECT(exe,
               texts,
               images,
               configs,  

After this you should run the following command from command prompt:  

    :~$ pyinstaller SJdownloader.spec  
    
you will find the executable SJdownloader in dist/SJdownloader/ under your current directory. You wil get a build/ directory also, it is better to remove that.
 
you can run it from terminal by typing:  
        
        :~$ ./SJdownloader

## Configure into system
You can use the application in the above mentioned manner, but it will be better to configure it into your system path so that you are not bounded to use it inside any directory. Run the following commands:  

        :~$ sudo mkdir /usr/share/sjdownloader-1.0.0
        :~$ sudo cp dist/SJdownloader/Icons/sjdownloader-logo.png /usr/share/pixmaps/
        :~$ sudo mv dist/SJdownloader/* /usr/share/sjdownloader-1.0.0/
        :-$ echo "/usr/share/sjdownloader-1.0.0/SJdownloader" > sjdownloader
        :-$ chmod +x sjdownloader
        :-$ sudo mv sjdownloader /usr/bin/

Now you can run the application by command <code>sjdownloader</code>.

##Add to start menu
Create a file named sjdownloader.desktop and run the command:  

        sudo mv sjdownloader.desktop  /usr/share/applications/

Your application is now ready to be used.

## Support
If you want to report the software, need help or want to suggest changes you can contact me at [@swati12jaiswal] (https://twitter.com/swati12jaiswal/) or drop me a mail at jaiswalswati94atTheRAteGMail Dot com.
Visit the [project page] (http://swati-jaiswal.github.io/SJdownloader/).