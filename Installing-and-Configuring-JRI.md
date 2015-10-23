Since you have clone the ECommerceApp repository and install the [CloudSim 3.0.3][CloudSim], [DVFS CloudSim package][DVFS], and [R][] dependencies, you'll need to install and configure the [JRI][].

[CloudSim]: https://github.com/Cloudslab/cloudsim/releases
[DVFS]: http://www.cloudbus.org/cloudsim/CloudSim_DVFS.rar
[R]: https://cran.r-project.org/mirrors.html 
[JRI]: https://rforge.net/JRI/index.html

## Linux

### 1 Install rJava
***

Open the R software and install rJava:

``install.packages("rJava")``

If you get an error, you might close the R software and make sure that the **LD_LIBRARY_PATH** is an environment variable your profile or the system profile. So, run the following command on terminal: 

``sudo locate libjvm.so``

Export the **LD_LIBRARY_PATH** variable with the output value of the previous command:

``export LD_LIBRARY_PATH={output path from locate command}/libjvm.so``

After export the **LD_LIBRARY_PATH** variable, you should open the R software and try the rJava install command again.


### 2  Configuring JRI on Eclipse
***

Add **JRI.jar** to the EComerceApp project:

`` Properties of ECommerceApp project > Java Build Path > Libraries tab > Add JARs...``

Add the **R_HOME** variable and set its value with **/usr/lib/R**  

``Run ­> Run Configuration ­> Environment tab > New...``

Locate the JRI installation folder on R: 

``system.file("jri",package="rJava")``

Now, add the ­Djava.library.path and set its value with the previous command output. 

``Run ­> Run Configuration ­> Arguments tab ­> VM arguments``

Example:

``­Djava.library.path=.:/home/deborah/R/x86_64­pc­linux­gnu­library/2.15/rJava/jri/``