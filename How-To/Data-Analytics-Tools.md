# How to Set Up Data Analytics Tools on a Mac
_How to install, configure and use various Scala, Python and R data analytics tools on the Mac_

## Step-by-step guide
1. Be sure downloaded version of XQuartz (not brew version) is installed.
2. Install R — use MRO Version. Download latest version from [here][1] then install dowloaded package (note: you will have to give permission to install in preferences).
3. Next download and install [RStudio][2]
4. Install optional R stuff:
	```
	brew install libsvg curl libxml2 gdal geos boost
	defaults write org.R-project.R force.LANG en_US.UTF-8 # do this if you get LC_TYPE warning when you start up RStudio
	mkdir -p /usr/local/R/site-library  # place to store libraries so that upgrades don't delete them
	mkdir -p ~/R/library     # for private stuff
	```
5. Create [personal R Profile][3].
6. Additional R packages to install:
	```
	# for package development
	packages <- c("devtools", "roxygen2", "testthat", "knitr")  
	ipak(packages)
	```
7. Install Python math libraries (if necessary, install w/pip2 as well):
	```
	pip3 install numpy
	pip3 install scipy
	pip3 install pandas
	pip3 install matplotlib
	```
8. Install Jupyter:
	```
	pip3 install jupyter
	```
9. Add Python 2.7 to Jupyter:
	```
	python2 -m pip install --upgrade ipykernel
	python2 -m ipykernel install
	```
10. Add scala kernel to Jupyter using [jupyter-scala][4]:
	```
	wget https://raw.githubusercontent.com/alexarchambault/jupyter-scala/master/jupyter-scala
	# edit the downloaded file & change scala version to latest on your Mac. Be sure it's a version jupyter-scala currently supports
	vi jupyter-scala   
	chmod +x jupyter-scala # after you save edited changes
	./jupyter-scala --force # need the "force" option if you've previously installed
	jupyter notebook # run Jupyter to see if you now have a scala option
	# delete the script - re-download next time you want to install for a new version of scala
	# When you do, be sure to check first that jupyter-scala supports that version)
	rm jupyter-scala
	```
11. Because Python is still in a bad place 10 years on, you need to add Python 2.7 support to Jupyter:
	```
	python2 -m pip install --upgrade ipykernel
	python2 -m ipykernel install
	# as above check kernel installed properly
	jupyter notebook
	```
 12. Add R kernel to Jupyter. Run R in console and then enter the following commands:
        ```
        packages <- c("repr", "IRdisplay", "evaluate", "crayon", "pbdZMQ", "devtools", "uuid", "digest")
        ipak(packages)
        devtools::install\_github('IRkernel/IRkernel')IRkernel::installspec(user = FALSE)
        #  as above check kernel installed properly
        jupyter notebook
        ```
13. Install Spark and modify logging to be less verbose (**this will have to be done every time brew updates the version**):
	```
	brew install apache-spark
	cd /usr/local/Cellar/apache-spark/2.x.0/libexec/conf/ # be sure to move to the appropriate "x" directory depending on version of spark
	cp log4j.properties.template log4j.properties
	vi log4j.properties file
	# look for line below and change INFO to ERROR so it looks like this:
	log4j.rootCategory=ERROR, console
	  
14. Modify Spark to install MongoDB connector and CSV datasource packages (other packages can be added as needed):
	```
	cd /usr/local/Cellar/apache-spark/2.2.0/libexec/conf/  # be sure to move to the appropriate directory depending on version of spark
	cp spark-defaults.conf.template spark-defaults.conf
	vi spark-defaults.conf
	# add the following line to the end of the file
	spark.jars.packages org.mongodb.spark:mongo-spark-connector_2.11:2.2.0,com.databricks:spark-csv_2.11:1.5.0
	```
15. Add Spark kernels to Jupyter using [Spark Magic][5] (in the past we used [Toree][6] but that doesn’t seem to be as actively developed):
	```
	pip3 install sparkmagic
	# Make sure that ipywidgets is properly installed by running
	jupyter nbextension enable --py --sys-prefix widgetsnbextension
	pip3 show sparkmagic # This shows the location where it's installed
	# cd to Location shown in previous command
	cd /usr/local/lib/python3.6/site-packages
	# install the wrapper kernels
	jupyter-kernelspec install sparkmagic/kernels/sparkkernel
	jupyter-kernelspec install sparkmagic/kernels/pysparkkernel
	jupyter-kernelspec install sparkmagic/kernels/pyspark3kernel
	jupyter-kernelspec install sparkmagic/kernels/sparkrkernel
	# Enable the server extension so that clusters can be programatically changed:
	jupyter serverextension enable --py sparkmagic
	```
16. Spark Magic works with [Livy][7]. Modify the Spark Magic config file so it connects to Spark servers you want–you should look at the [example file][8] for guidance:

	`vi  \~/.sparkmagic/config.json # enter your Json configuration`

17. 

[1]:	https://mran.microsoft.com/download/#download
[2]:	https://www.rstudio.com/products/rstudio/download/
[3]:	https://github.com/FourMInfo/MacOSXWiki/blob/master/.RProfile
[4]:	https://github.com/jupyter-scala/jupyter-scala
[5]:	https://github.com/jupyter-incubator/sparkmagic
[6]:	https://github.com/apache/incubator-toree
[7]:	https://github.com/cloudera/livy
[8]:	https://github.com/jupyter-incubator/sparkmagic/blob/master/sparkmagic/example_config.json