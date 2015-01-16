Welcome to SJdownloader build instructions for windows.  
# Walkthrough
1. [Build requirements] (#build-requirements)
2. [Getting the source] (#getting-the-source)
3. [Create executable] (#create-executable)
4. [Support] (#support)

## Build requirements
You will need pyinstaller for creating the application executable and wxpython for source compilation.
* Pyinstaller:  
  * Download pyinstaller from [here] (https://pypi.python.org/pypi/PyInstaller/2.0)  
  * Or if you have [pip] (https://bootstrap.pypa.io/get-pip.py) installed, you should run the following from command prompt:  

        pip install pyinstaller  

  Note: If you download pip from the above link, run the downloaded script with <code>python get-pip.py</code> (may require admin access). After this, run <code>C:\PythonXX\Tools\Scripts\win_add2path.py</code>.  
* wxpython from [here] (http://wxpython.org/download.php#msw)

## Getting the source
Get the source by either of following ways:  
* Clone the repository.  

        >git clone https://github.com/swati-jaiswal/SJdownloader.git  
* Download the source from [here] (https://github.com/swati-jaiswal/SJdownloader/releases/download/v1.0.0/SJdownloader-1.0.0.zip) and extract the archive.  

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

## Configure into system
Move the SJdownloader directory from dist/ to C:\Program Files\.  
The application is now ready to be used.

## Support
If you want to report the software, need help or want to suggest changes you can contact me at [@swati12jaiswal] (https://twitter.com/swati12jaiswal/) or drop me a mail at jaiswalswati94atTheRAteGMail Dot com.
Visit the [project page] (http://swati-jaiswal.github.io/SJdownloader/).