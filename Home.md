<h1 align='center'>Locating roots VIA Change in Sign - LRCS-V1</h1>

## Overall Flows

This program aims to locate the roots of a polynomial up to any degree. It works as so:
1) Locate stationary points of polynomial VIA Differentiation and recursion
2) Scan through if any of the stationary points are roots themselves (this is to filter out roots that touch the X axis, processing them through the oscillation algorithm would break it as detecting a sign change would be impossible)
3) Take the first leftmost stationary point And judge whether there's a root beyond in the negative direction (if its a minimum and above the X axis, that means that there isn't a root beyond, similarly if its a max and below the X axis, there's special logic for inflection points)
4) Look at pairs of stationary points and see if there's a sign change between them, if so, there's a root residing in between em.
5) Once a root is detected, we pass it into the **SignChangeScanner** module, This module will go from the first stationary point to the next, once it detects the sign change, it will go backwards in much smaller intervals. it will carry on like this till the root is located to a certain degree of acuraccy
6) It will conduct the SignChangeScanner for all detected roots and return them all in an array