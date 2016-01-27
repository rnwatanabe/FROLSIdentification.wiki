Generalized Frequency Response Function (GFRF)

Considering a NARX model, we can write the model as:

![](http://mathurl.com/jhhzfxv.png) 

To obtain the ![](http://mathurl.com/z7gppj7.png) is use the function [modelLags](https://github.com/rnwatanabe/FROLSIdentification/blob/master/modelLags.m) and then the function [findCCoefficients](https://github.com/rnwatanabe/FROLSIdentification/blob/master/findCCoefficients.m).

After having the ![](http://mathurl.com/z7gppj7.png), the GFRF of degree _n_ of this model can be obtained recursively using the expression below found by [Peyton-Jones, J. C and Billings, S. A. (1989)](http://www.tandfonline.com/doi/abs/10.1080/00207178908953474). 


![](http://mathurl.com/h4utupe.png)



