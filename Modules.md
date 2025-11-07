# CORE

main modules, 2nd from main.py

## RootFinder

I: `Polynomial: list[list[str], DPAcuraccy:int`

O: `Roots: list[int]`

This is the main root finder module, It's 2nd from main.py. When the stationary point module wants to find the roots of the derivative, it recurrs back to this. All the sub modules are called from here

# Base

Big algorithms, includes oscillation, Stationary point processing, stationary point locating

## SignChangeScanner

I: `StartingPoint:float, EndFlag:float, PolyNomial: list[list[str]], DPAccuracy: int`

O: `Union[list[float], bool]`

There were some technical difficulties with this a python's default Range does not support increment by floats. Hence a custom double While loop was implemented.

Conditions were dynamic and switched in ascending powers of `(-1)` to change direction everytime the root was passed. Increments were `2^(-incrementCount)`, this allowed increments to become smaller and smaller and acurately reach the root

## Stationary Point Processor

I: `Polynomial: list[list[str]], stationaryPoints: list[int]`

O: `StationaryPointRoots: list[list[int]]`

It takes in an array of stationary points that are sorted in ascending order. It first checks if any points themselves are roots, those startionary points are considered seperately. Next it loops through the array and it compares each point with the one in front. If a sign change (of FX) is detected, there's a root between them and it's saved.

## Find Stationary points

I: `derivative:list[list[str]], dpAccuracy:int`

O: `stationaryPoints: list[int]`

It finds the stationary points of a derivative. It simply recurrs back to rootfinder. If it's a quadratic it breaks to recurrsion and simply solves it VIA the quadratic formula. There's a failsafe for a base 1 scenario too.

## Edge Root Scanner

I: `Point: int,PolyNomial:list[list[str]]`

O: `Root: Int`

This function looks at the End stationary point, and judging if it's a max that's FX(x) > 0, or a min FX(x) < 0, it can judge and look for a root accordingly

there's a special case for inflection points. On page 12 of the PDF, there's documentation further.


# Functional

Smaller programs that would be used by the base modules


## Computing FX

I: `Polynomial: List[List[str]]`, `X: Int`

O: `FX: Int`

Loop through each term and sum the multiplication of the coefficient with X raised to the terms exponent

## Derivative Calculation

I: `Polynomial: List[List[str]]`

O: `Polynomial: List[List[str]]`

It simply conducts a Power rule differentiation with each term. Constants are eriadicated and non existent terms aren't considered

## Quadratic Root finder

I: `Polynomial: list[list[str]]`

O: `Roots: list[list[int]]`

Finds Quadratic roots. It's meant to integrate as part of the final Stationary point finder. Please refer the PDF for more info on it's integration

## Linear Compute

I: `polynomial: list[list[str]]`

O: `root: int`

Simply finds the root of a linear function, (negative of the Y intercept)

## Nature of Point

I: `PolyNomial:list[list[str]],point:int, direction:str`

O: `'MAX' or 'MIN'`

This simply finds if the stationary point is a max or minium VIA the 2nd derivative. 

Now if the point is an inflection point, It will look 100 towards the direction where it goes infinte (this is mean for classification of Edge stat points, HENCE there'll be no more stationary points beyond this, hence it's safe to find it as so)

# System

System programs such as Input processing

## Input Processing

**Input format**: `7X^6 + 4X^2 - 8X^3 + 3x + 3`

**I**: `Polynomial: string`

**O** `Polynomial: List[List[str]]`

### Input cleansing

Make all the X's Capital and Eradicate all blank spaces VIA Regex

### Decoding: 

Split through the Operators `['+','-']` into an array
 
`7X^6 + 4X^2 - 8X^3 + 3x + 3` --> `["7X^6", "4X^2", "-8X^3", "3x", "3"]`

Take each term, and split it into coefficient and exponent to leave the computed form

`["7X^6", "4X^2", "-8X^3", "3x", "3"]` --> `[["7","6"], ["4","2"], ["-8","3"], ["3","1"], ["3","0"]]`

Note: Special cases for exponents of 1 and 0


# Utils

Utilities such as error handling and logging

## Logger [UTIL]

Custom Logging module, Clears all logs when environment is set to Prod (`ENVIRONMENT != 'DEV'`)

## Custom Error Handler [UTIL]

Custom Error handling module

## Custom Time Sleeper [UTIL]

Custom Time handling module, Dissables in Prod (`ENVIRONMENT != 'DEV'`)