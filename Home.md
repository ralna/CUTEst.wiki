<p>
&nbsp;<span style="color:rgb(255,153,0)"><span style="font-family:verdana"><span style="font-size:xx-large"><em><strong>CUTEst</strong></em></span></span></span></p>

<span style="color:#FF0000"> CUTest </span>

<p>
<em><span style="color:rgb(255,153,0)">a Constrained and Unconstrained Testing Environment on steroids</span></em></p>

<p align="justify">
<strong>CUTEst</strong> is the latest evolution of CUTE, the constrained and unconstrained testing environment for numerical optimization.</p>

<p align="justify">
Linux and OSX users wishing to install with gcc/gfortran may install CUTEst using the <a href="https://github.com/dpo/homebrew-cutest">Homebrew</a> package manager.</p>

<p align="justify">
To use CUTEst, you will need to install three packages, archdefs, SIFDecode and CUTEst. To keep things simple, install all three packages in the same directory:</p>

<ul>
	<li>To download archdefs using svn,</li>
</ul>

<p>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; svn checkout --username anonymous <a href="http://github.com/ralna/ARCHDdefs">https://github.com/ralna/ARCHDefs/trunk</a> ./archdefs</p>

<p> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; (with a blank password if prompted), or, using git, </p>

<p>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; git clone <a href="http://github.com/ralna/ARCHDdefs">https://github.com/ralna/ARCHDefs</a> ./archdefs</p>

<p> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; or go to the web page&nbsp;</p>

<p>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp;<a href="https://github.com/optimizers/archdefs-mirror/releases">https://github.com/optimizers/archdefs-mirror/releases</a></p>

<p>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;and download/unpack one of the available&nbsp;stable zip or tar bundles.</p>

<ul>
	<li>To download SIFDecode using svn,</li>
</ul>

<p>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; svn checkout --username anonymous <a href="http://github.com/ralna/SIFDecode">https://github.com/ralna/SIFDecode/trunk</a> ./sifdecode</p>

<p> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; (with a blank password if prompted), or, using git, </p>

<p>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; git clone <a href="http://github.com/ralna/SIFDecode">https://github.com/ralna/SIFDecode</a> ./sifdecode</p>

<p> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; or go to the web page&nbsp;</p>

<p>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<a href="https://github.com/optimizers/sifdecode-mirror/releases">https://github.com/optimizers/sifdecode-mirror/releases</a></p>

<p>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp;and download/unpack one of the available stable zip or tar bundles.</p>

<ul>
	<li>To download CUTEst using svn,</li>
</ul>

<p>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; svn checkout --username anonymous <a href="http://github.com/ralna/CUTEst">https://github.com/ralna/CUTEst/trunk</a> ./cutest</p>

<p> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; (with a blank password if prompted), or, using git, </p>

<p>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; git clone <a href="http://github.com/ralna/CUTEst">https://github.com/ralna/CUTEst</a> ./cutest</p>

<p align="justify">
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; or go to the web page</p>

<p>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<a href="https://github.com/optimizers/cutest-mirror/releases">https://github.com/optimizers/cutest-mirror/releases</a></p>

<p>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; and download/unpack one of the available stable zip or tar bundles.</p>

<p align="justify">
Next, set the environment variables $ARCHDEFS, $SIFDECODE and $CUTEST, respectively, to point to the instalation directories used above. If you intend to use the Matlab interfaces, also set the environment variable $MYMATLAB to&nbsp;<em> </em>point to the directory containing your installed Matlab; Matlab&#39;s mex executable should be found under $MYMATLAB/bin.</p>

<p align="justify">
Now move to the ./cutest directory, enter the command $ARCHDEFS/install_optsuite and follow the instructions.</p>

<p align="justify">
Remember to set the environment variables as indicated by the installation scripts.</p>

<p align="justify">
To obtain the test problem set,&nbsp; either download it using</p>

<p>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; svn checkout --username anonymous <a href="http://ccpforge.cse.rl.ac.uk/svn/cutest/sif/trunk">http://ccpforge.cse.rl.ac.uk/svn/cutest/sif/trunk</a> ./sif</p>

<p>
or download/unpack one of the available stable zip or tar bundles from&nbsp;</p>

<p>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<a href="https://gitlab.com/dpo/mastsif-mirror/tags">https://gitlab.com/dpo/mastsif-mirror/tags</a></p>

<p>
or see</p>

<p>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp;<a href="ftp://ftp.numerical.rl.ac.uk/pub/cutest/sif/mastsif.html">ftp://ftp.numerical.rl.ac.uk/pub/cutest/sif/mastsif.html</a></p>

<p align="justify">
A further set of quadratic programming test problems by Maros and Meszaros may be downloaded using</p>

<p>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; svn checkout --username anonymous <a href="http://ccpforge.cse.rl.ac.uk/svn/cutest/sif/trunk">http://ccpforge.cse.rl.ac.uk/svn/cutest/marosmeszaros/trunk</a> ./marosmeszaros&nbsp;</p>

<p align="justify">
or download/unpack one of the available stable zip or tar bundles from&nbsp;</p>

<p>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<a href="https://github.com/optimizers/maros-meszaros-mirror/releases">https://github.com/optimizers/maros-meszaros-mirror/releases</a></p>

<p>
or see</p>

<p>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<a href="ftp://ftp.numerical.rl.ac.uk/pub/cutest//marosmeszaros/marmes.html">ftp://ftp.numerical.rl.ac.uk/pub/cutest//marosmeszaros/marmes.html</a></p>

<p align="justify">
A short description of the design and scope of CUTEst is&nbsp;available as</p>

<p>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; <a href="http://purl.org/net/epubs/work/65540">http://purl.org/net/epubs/work/65540</a>.</p>
