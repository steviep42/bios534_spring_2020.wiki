This course involves the use of the R and Python languages along with supporting machine learning packages. Students are expected to use their laptops as part of their coursework. None of the language installations or packages are particularly large and should therefore comfortably fit onto even older laptops. Students can use laptops equipped with Microsoft Windows, Apple OSX, or Linux. 

## Languages

### Installing R

If you have a recent version (less than a year) of R already installed then you should be fine. If you don't yet have R installed then proceed to http://cran.rstudio.com and select the link appropriate for your operating system. After the package has downloaded then double-click it to complete the installation.

[[https://github.com/steviep42/bios534_spring_2019/blob/master/pics/install_R.png]]

### R Studio

While the Base R package comes with a built in Graphical User Interface, the R Studio IDE is the preferred GUI for managing your work in R. It provides an excellent environment for developing code. If you already have a working installation of R Studio then there is no need to do anything. If you do not yet have R Studio installed then [go here](https://rstudio.com/products/rstudio/download/#download) and select the link appropriate for your operating system. Once the package has been downloaded then double click it to complete the installation. 

[[https://github.com/steviep42/bios534_spring_2019/blob/master/pics/rstudio.png]]


## Python

Python can be installed on all major operating systems although it comes preinstalled on Apple OSX machines. However students should use the Anaconda to help manage their Python environment since it sets up a virtual environment that does not interfere with any version of Python already installed. Proceed to the [Anaconda site](https://www.anaconda.com/distribution/) and select the GUI package for Python 3.7 appropriate for your operating system. Once downloaded, double click the installer. 

[[https://github.com/steviep42/bios534_spring_2019/blob/master/pics/python3.png]]

Another advantage of using Anaconda is that is comes prepackaged with most of the machine learning packages you will need to execute code in this course. After the installation, the python installation will be available at the command line. Anaconda installs Python 3.7 and supporting packages into your home folder. On OSX it will install into /Users/yourname/opt 

      (base) steves-mbp-2:~ esteban$ which python
       /Users/esteban/opt/anaconda3/bin/python
      (base) steves-mbp-2:~ esteban$ 
      (base) steves-mbp-2:~ esteban$ python
       Python 3.7.4 (default, Aug 13 2019, 15:17:50) 
      [Clang 4.0.1 (tags/RELEASE_401/final)] :: Anaconda, Inc. on darwin
      Type "help", "copyright", "credits" or "license" for more information.
      >>> 

Anaconda comes with the Pycharm IDE but you can use any editor you wish such as Atom of the MS Visual Code Studio. A popular choice is the user of Jupyter Notebooks. To start a Jupyter notebook do the following:

      $ jupyter notebook
      [I 18:26:31.506 NotebookApp] JupyterLab extension loaded from /Users/esteban/opt/anaconda3
      [I 18:26:31.506 NotebookApp] JupyterLab application directory is /Users/esteban/opt/
      [I 18:26:31.509 NotebookApp] Serving notebooks from local directory: /Users/esteban
      [I 18:26:31.509 NotebookApp] The Jupyter Notebook is running at:
      [I 18:26:31.509 NotebookApp] http://localhost:8888/?token=957c5cf724b3d71d67f31654f34e04d71f8ea8853aaf5b16
      [I 18:26:31.509 NotebookApp]  or http://127.0.0.1:8888/?token=957c5cf724b3d71d67f31654f34e04d71f8ea8853a

[[https://github.com/steviep42/bios534_spring_2019/blob/master/pics/jupyt.png]]

### Anaconda Navigator

As part of the Anaconda installation you get something called the "Anaconda Navagitor" which, if you click, will allow you to launch Jupyter notebooks or a command line by clicking install packages 