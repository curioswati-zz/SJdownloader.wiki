Welcome to SJdownloader build instructions for windows.  
# Walkthrough
1. [Build requirements] (#build-requirements)
2. [Getting the source] (#getting-the-source)
3. [Create executable] (#create-executable)
4. [Create installer] (#create-installer)

## Build requirements
You will need pyinstaller for creating the application executable and Inno setup for creating installer package.  
Download pyinstaller from [here] (https://pypi.python.org/pypi/PyInstaller/2.0)  
or if you have [pip] () installed, you should run the following from command prompt:  
    pip install pyinstaller  

You can get Inno setup [here] ().  
Download the setup and install by following the steps.

## Getting the source
Get the source by either of following ways:  
1. git clone https://github.com/swati-jaiswal/SJdownloader.git  
2. Download the source from [here] (https://github.com/swati-jaiswal/SJdownloader/releases/download/v1.0.0/SJdownloader-1.0.0.zip) and extract the archive.  

In both cases you get a source directory named sjdownloader and some text files.

##  Create executable
Open the command prompt and type following commands:  

    >cd /path/to/source
    >pyi-makespec --noconsole --icon=sjdownloader/Icons/Logo.ico --onedir sjdownloader/SJdownloader.py  

You will get a file named SJdownloader.spec in the current directory.  
Now modify the spec file, add the following after the call to Analyse, it should look like:  

    # -*- mode: python -*-  
    a = Analysis(['sjdownloader\\SJdownloader.py'],  
                 pathex=[\path\of\the\source],  
                 hiddenimports=[],  
                 hookspath=None,  
                 runtime_hooks=None)  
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

    pyinstaller SJdownloader.spec  
    
you will find the executable SJdownloader.exe in dist/SJdownloader/ under your current directory.  

If you want to report the software, need help or want to suggest changes you can contact me at @swati12jaiswal or drop me a mail at jaiswalswati94atTheRAteGMail Dot com.
Visit the [project page] (http://swati-jaiswal.github.io/SJdownloader/).