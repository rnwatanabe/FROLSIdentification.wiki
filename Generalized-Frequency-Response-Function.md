Considering a NARX model, we can write the model as:

![](http://mathurl.com/jhhzfxv.png) 

To obtain the ![](http://mathurl.com/z7gppj7.png) of a NARX model,  the function [modelLags](https://github.com/rnwatanabe/FROLSIdentification/blob/master/modelLags.m) and then the function [findCCoefficients](https://github.com/rnwatanabe/FROLSIdentification/blob/master/findCCoefficients.m) are used.

After having the ![](http://mathurl.com/z7gppj7.png), the GFRF of degree _n_ of this model can be obtained recursively using the expression below found by [Peyton-Jones, J. C and Billings, S. A. (1989)](http://www.tandfonline.com/doi/abs/10.1080/00207178908953474). 


![](http://mathurl.com/h4utupe.png)

where:

![](http://mathurl.com/zgumz58.png)

This recursive function was implemented using the Symbolic Math Toolbox of Matlab in the function [buildHn](https://github.com/rnwatanabe/FROLSIdentification/blob/master/buildHn.m), which returns each _H<sub>n</sub>_.

As for the GFRF computation just the dynamic components of the model are considered, if the NARX model has a constant term, it must be removed before the GFRF evaluation. This is done with the function [removeConstant](https://github.com/rnwatanabe/FROLSIdentification/blob/master/removeConstant.m).
