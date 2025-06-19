## Structure

The project is loosely structured into two main branches, the backend handles all of the math, as well as methods to generate tangents and curvatures given a list of points. The other part of the project are the solutions, each solution is a static class named after the researcher or researchers who described it. For example `ClothoidX.ClothoidSolutionWaltonMeek` has methods of interpolation described by Walton & Meek. Each solution set will have at least a G1 or G2 method to connect two points with G1 or G2 continuity, and they will also have a corresponding Spline method, to build a single curve that passes through every given point.

## Quick start

You have a list of points and you just wanna build a curve from it. First of all ensure your points are within a `System.Numerics.Vector3()` with the X and Z values as your position. The Y value will be ignored. From there just choose a solution that fits your needs (read up on them to find out more) and call its `G1Spline()` or `G2Spline()` method with your list of Vector3 points as the input. These methods will return a `ClothoidCurve` object. To get a list of points on this curve, call `curve.GetSamples(numSamples)`. Now you have `numSamples` evenly spaced samples of your curve. As a tip, it is better to call `curve.GetSamples(curve.Count * numSamples)` to prevent curve resolution issues on longer curves. `curve.Count` is the number of `ClothoidSegment` objects that are contained in the curve.

## What is a Clothoid?

A clothoid is a type of spiral where the curvature changes linearly with arc length.

$k_{f} = k_{o} + k's$

where:

- $k_{f}$ is the final curvature
- $k_{o}$ is the initial curvature
- $k'$ is the curvature derivative (sharpness)
- $s$ is the arc length

Integrating the curvature with respect to arc length gives us the tangent angle as a function of arc length.

$\theta(s) = \int_0^s k_{o} + k'LdL = k_{o}s + \frac{k's^2}{2}$

$\theta(s)$ is the angle of the tangent line at each point along the curve. So to find the actual values we can integrate the sine and cosine of the tangent angle. 

$x(L) = \int_0^L \cos{\theta(s)}ds$

$y(L) = \int_0^L \sin{\theta(s)}ds$

where:

- $L$ is the total arc length along the curve

These are called Fresnel integrals since the tangent is a function of the arc length and they cannot be represented by elementary fuctions. Numerical methods and approximations are used. This library has multiple methods to calculate the Fresnel integrals.

## What the Library Does

ClothoidX offers several features built on top of this representation:

- **G1 and G2 interpolation** between nodes
- **Path sampling** at constant arc length intervals
- **Multiple algorithm implementations**, including standard approximations and numerical solvers

## Use Cases

Some uses for clothoid curves include:

- Road and railway design  
- Autonomous vehicle and robot path planning  
- Visual smoothing of camera or animation paths  
- Geometric modeling with curvature constraints
- Contour completion (shape completion)
- Graphic design (pen strokes, etc)