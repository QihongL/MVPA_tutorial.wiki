<h3>
MVPA tutorial - Rogers lab brain imaging unit  
</h3>

Pattern classification problems in the context of neuroimaging data are often highly <a href = "https://en.wikipedia.org/wiki/Underdetermined_system">underdetermined</a>. For example, a typical <a href = "https://en.wikipedia.org/wiki/Functional_magnetic_resonance_imaging">fMRI</a> data might have 100,000 features (voxels) with only a few hunderds of training examples (stimuli presented). In this case, we have infinitely solutions and we have to pick one solution that is more "reasonable" out of infinitely many of them. To tackle this issue of underdeterminacy while fitting whole brain models (i.e. without pre-defining <a href = "https://en.wikipedia.org/wiki/Region_of_interest">ROI</a>), we tend to use sparse methods, such as the Logistic <a href = "http://statweb.stanford.edu/~tibs/lasso.html">LASSO</a>, which will be the main focus of this tutorial.  

The content is listed on the **right hand side** -> 
<br>
<br>
<p align="center">
</p>
<img src = "https://github.com/QihongL/MVPA_tutorial/blob/master/pics/normball_l1l2.png" width = 500>

Picture from: <a href = "http://statweb.stanford.edu/~tibs/ElemStatLearn/">
The Elements of Statistical Learning</a>
