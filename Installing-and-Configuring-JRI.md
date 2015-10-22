Since you have clone the ECommerceApp repository and install the [CloudSim 3.0.3][CloudSim], [DVFS CloudSim package][DVFS], and [R][] dependencies, you'll need to install and configure the [JRI][].

[CloudSim]: https://github.com/Cloudslab/cloudsim/releases
[DVFS]: http://www.cloudbus.org/cloudsim/CloudSim_DVFS.rar
[R]: https://cran.r-project.org/mirrors.html 
[JRI]: https://rforge.net/JRI/index.html

## Linux

Open the R software and install rJava:

``install.packages("rJava")``

If you get an error, you might close the R software and make sure that the **LD_LIBRARY_PATH** variable is global. So, run the following command on terminal: 

``sudo locate libjvm.so``

Export the **LD_LIBRARY_PATH** variable with the output value of the previous command:

``export LD_LIBRARY_PATH={output path from locate command}/libjvm.so``

After export the **LD_LIBRARY_PATH** variable, you should open the R software and try the rJava install command again.