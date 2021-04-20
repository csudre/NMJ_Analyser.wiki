Welcome to the NMJ_Analyser wiki!
The following is a very detailed step by step installation of the NMJ_Analyzer - from python3 and module installation to the use of the framework

## Step 1.- Installation of Python
* Python3 is required for NMJ-Analyser installation. If python3 is not installed, NMJ-Analyser will not work.

### **Mac OSX:** 
* On your Mac, type ‘terminal’ in spotlight search. A command line window pops up and type “python3 –version”. As a result, you should get “Python V3.x.x.” as an output (or the installed python version on your machine). If error pops up, you need to install python3 on your Mac OSX. 
* To install python3 in your machine, please go to the following link: https://www.python.org/downloads/mac-osx/ 

### Windows: 
* On your Windows machine: type “cmd” in Start menu. A command line window pops up and type “python —version” (python*hypen*hypen*version) or “python -V” to confirm it is installed. As a result, you should get “Python 3.x.x.” as an output (or the installed python version on your machine).. If error pops up, you need to install python3 on your machine. 
* For simplicity, we use “Miniconda" environment to install python modules when working in windows. Please download Miniconda “32” or “64” depending of your machine https://docs.conda.io/en/latest/miniconda.html. This environment comes with Python 3.8 pre-installed by default. 
* To confirm python is successfully installed in your machine, please type “miniconda” in the Start menu. A Miniconda command line should come up  (similar to the “cmd” command). 
* In the miniconda command line  type “python -- version” (python*hypen*hypen*version). As a result, you should get “Python 3.x.x.” as an output.

## Step 2.- Installation of modules
Please install the following modules installation:
* sciPy, for multidimensional image processing: [https://www.scipy.org/install.html](https://www.scipy.org/install.html)
* pillow, for reading images: [https://pillow.readthedocs.io/en/stable/installation.html](https://pillow.readthedocs.io/en/stable/installation.html)
* glob, for finding the pathnames: [https://docs.python.org/3/library/glob.html](https://docs.python.org/3/library/glob.html)
* os: [https://pypi.org/project/os-sys/](https://pypi.org/project/os-sys/)
* numpy: [https://numpy.org/install/](https://numpy.org/install/)
* argparse: [https://pypi.org/project/argparse/](https://pypi.org/project/argparse/)
* pandas: [https://pandas.pydata.org/pandas-docs/stable/getting_started/install.html](https://pandas.pydata.org/pandas-docs/stable/getting_started/install.html)
* sys: [https://docs.python.org/3/install/](https://docs.python.org/3/install/)
* scikit-image:[https://scikit-image.org/docs/dev/install.html#install-via-pip ](https://scikit-image.org/docs/dev/install.html#install-via-pip )

### **Mac OSX:**
* pip3 installation is critical for NMJ-Analyser. If Python3 or older version is installed, pip3 comes installed by default. To confirm pip3 is pre-installed type “pip3 --version” in the command line of your Mac OSX.
* If pip3 is not preinstalled by default. On the command line type “sudo easy_install pip” to install pip3 (please, notice the underscore between ´easy and install´). You will be required to type your administrative password. 

![](https://user-images.githubusercontent.com/40060311/115224206-7d5b2b00-a104-11eb-9aa4-7b1240ef6f02.png)

To install modules on your Mac OS X terminal type:
* pip3 install scipy
* pip3 install pillow
* pip3 install glob2
* pip3 install numpy
* pip3 install pandas
* pip3 install nibabel
* pip3 install scikit-image (or python -m pip install -U scikit-image) or pip3 install skimage
* pip3 install tk

Most of these packages should be installed by default. Please verified that all packages were installed correctly.

### Windows 10:
	On the miniconda terminal, type:

* conda install pip
* conda install scipy ( or “conda install -c anaconda scipy”)
* conda install pillow
* conda install pandas
* conda install numpy
* conda install scikit-image
* conda install -c conda-forge nilabel (or conda install nibabel)
* conda install tk
* conda install wheel

Please notice that depending on the python/conda version some commands may change a 
bit. If the “conda install ‘package_name’ “ won’t work, try replacing ‘conda by pip’: “ pip install ‘package_name’ “ in the same miniconda terminal.
Please proceed to update previous installed packages if necessary when installing 

![](https://user-images.githubusercontent.com/40060311/115225885-8220de80-a106-11eb-98c2-06fdb02daf8f.png)		
 
## Step 3.- NMJ-Analyser installation
### Mac OSX
* At this stage, Python3 or older version and modules should be correctly installed. Please refer to the following link if have any troubles. https://pip.pypa.io/en/stable/installing/
* Open the terminal and copy “pip3 install nmjanalyzer”. It will automatically start the installation. Please write exactly as it is to avoid errors. If errors persist, type in the command line “pip install -i https://test.pypi.org/simple/ nmjanalyzer”. The software is hosted at [https://pypi.org/project/nmjanalyzer/](https://pypi.org/project/nmjanalyzer/)
 
 ![](https://user-images.githubusercontent.com/40060311/115438276-1cffe280-a205-11eb-855e-bfda0f7bc6bc.png)

* To start NMJ-Analyser interface, type “nmj_analyzer” in the terminal (nmj*underscore*analyzer) 

![](https://user-images.githubusercontent.com/40060311/115438315-27ba7780-a205-11eb-8100-a4b98637ad71.png)

* If GUI interface (see below) come up automatically, NMJ-Analyser is successfully installed.

![](https://user-images.githubusercontent.com/40060311/115438335-2db05880-a205-11eb-9db7-ed1d240e432d.png)
 

### Windows
* After installation of conda, python and modules using the Miniconda terminal, type “pip install nmjanalyzer” in the miniconda terminal.
* Then, type “nmj_analyzer” (or NMJ_ANALYZER) in the command line of the miniconda terminal. Depending on your computer properties, this make take few seconds or minutes.  

![](https://user-images.githubusercontent.com/40060311/115438350-31dc7600-a205-11eb-9734-2c8f322dbbd1.png)
 
## Step 4.- Running NMJ_Analyzer
* Download the MouseTest_sample.zip file from [https://github.com/csudre/NMJ_Analyser](https://github.com/csudre/NMJ_Analyser) (See below, click in “Code -> Download ZIP”)
 
![](https://user-images.githubusercontent.com/40060311/115438362-34d76680-a205-11eb-85db-bdccad69e062.png)

* Identify and unzip the MouseTest_sample.zip. file. You will find three files: Readme.txt, an .lsm file and a folder named “Image_sample” that contains samples images.
& In the GUI interface window type the “X ” and “Z” values of your images. “X” refers to the pixel size and is dependent of the resolution of the image (“X” and “Y” axes). ẑ refers to slide interval of the Z-stack (projection). These parameters may vary across labs.
* Threshold is setup at 64. Users can find their own threshold depending of the intensity of their image signals and quality of staining. 
* Set up the “path to images” and “path to save output” (see below). 


### Mac OSX 

![](https://user-images.githubusercontent.com/40060311/115438377-3a34b100-a205-11eb-98d7-4e3a6318fe36.png)

###  Windows

![](https://user-images.githubusercontent.com/40060311/115438392-3dc83800-a205-11eb-9c7d-d3527e231679.png)


* To run NMJ-Analyser, click on “Process”. Depending on the machine, it may take few seconds to minutes.
* This generates the “ExtractedTableFinFilled_.csv” file, and other three files, on the output directory (here Desktop), which contains the raw data for the sample image. Full description of the variables output can be found in the dictionary.csv at [https://github.com/csudre/NMJ_Analyser](https://github.com/csudre/NMJ_Analyser).


Working with your own images
* 3D stacks should be converted into individual nerve terminal and endplate files (plane view, .TIFF,.JPEG or .PNG). See the image_sample folder downloaded from https://github.com/csudre/NMJ_Analyser
* Create a folder “My_IMAGES” with images file containing the keyword red or RED (endplate staining), or green or GREEN (nerve staining). The images should be ordered numerically (i.e. Mouse1_GREEN_0001.jpg.... Mouse1_GREEN_0010.jpg).
Identify the directory of the input and output folder.


For NMJ-Analyser related topics or NMJ analysis/plotting scripts using R/RStudio, please go here [https://github.com/alanmejiamaza ](https://github.com/alanmejiamaza )
