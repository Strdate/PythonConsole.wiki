This page is under construction

# CurveBuilder
CurveBuilder is a Python tool for designing road curves and railroad curves according to real world design constraints. By designing the curves according to real world standards, the road in the game can get a more realistic appearance. This tool is most useful for highways, countryside roads and railroads. For access roads inside a city it can be tricky to fit the curve if there is not a lot of space available.

CurveBuilder consists of two scripts: curveapp.py and curvetools.py. Most of the underlying functions are kept in curvetools.py, while curveapp.py contains the curve() function, which is the intended user interface of CurveBuilder.

**curve**(_cba, left=True, radius=100, vlength=100, n=0, ramp=False_)
* _cba_ - the clipboard array of PythonConsole, containing the currently selected objects. If cba[0] is a node of a network, the curve will be built using the same network type as the node. Else, the curve will be built as a gravel road. 

* _left_ - (True/False) specifies whether the curve turns to the left or to the right, as seen from the start vector.

* _radius_ - (float/None) specifies the desired curve radius. Set to None if you just want to design the curve by the vector length.

* _vlength_ - (float/None) specifies the maximum vector length of the curve. Set to None if you just want to design the curve by the radius.

* _n_ - (integer) specifies the number of full rotations to add to the curve. Set this to 1 (or above) to build a spiral. You will most likely never need to set n any higher than 1. Keep in mind that the road is built at ground level, elevation will need to be set manually with the MoveIt mod.

* _ramp_ - (True/False) if set to True, this allows the curve to use a longer transition length, as often seen in highway ramps at interchanges.

## A brief introduction to road design
A road should be useful, safe, and aesthetically pleasing. The most efficient route from A to B is typically a straight line, and intuitively that might also appear to be the safest type of road. However, long straights can make the driver unfocused and can also reduce the sense of speed, so that when eventually there is a curve, the risk of an accident is increased. It can also be argued that endless straights are not very aesthetically pleasing. For these reasons, engineers like to add curves to the roads, even when it's not warranted by the terrain or by other obstacles.

### Continuity
A central term in road design is continuity. A well designed road should be continuous, in several aspects. The most fundamental of these aspects is the position of the road. We don't want a road with gaps in it. A road that abruptly ends at one point and then starts again at the other side of the town is not a very useful road. In order to get from A to B we need to road to be continuous, so that we can follow it all the way. This is obvious to most people, but it is still worth mentioning as an introduction to the concept of continuity. 

### Tangent
The tangent of the road can be thought of as the direction of the road. 

### Radius and curvature

One way to describe a curve is to talk about the radius of the curve. Imagine the curve as a circle segment, the radius is then the distance from any point along to curve to the center of that circle. Alternatively you can talk about the curvature, _k_, of the curve, which describes the rate at which the curve bends. For roads, curvature is often a more intuitive term than radius, since there is a direct relationship between curvature and the position of the steering wheel. When angle is measured in radians (2π radians = 360 degrees), the arc length _L_ of a circle segment is equal to the radius, _R_, multiplied by the angle _θ_. We can shuffle some terms around in this equation and we end up with _θ_/_L_ = 1/_R_, i.e. the rate of angle change per curve length is equal to the inverse of the radius. This rate of angle change is what we define as curvature, _k_, and that means that the curvature is equal to 1/_R_.

![](https://lh3.googleusercontent.com/Zjk5jbCBKRgOo2fvI1dKU8Y0p4Sr3NWH5wd9OJOARGiuYUAIN90XcCmpBx9HBjOfg-G3-LAat93N268bmIzHnWhm5XVgl7BD6HRPozUberXUw0pYjix1HljxrYk3-9bNJAxNotPu6zL3Acp7713-i2_QXE0vUbvGsk7XAqKRoT6Q8eoNWKbJEejF8eZLLpLRQkuxZuOjc30XCmFwBIWYFTKaOnvudr_S3Fy59KesMftmKvq0oE0OO6OXJD7svuW_UmIcdOaqI3J3nZNLVrbH6wHd8CekkC-5JT9K43bGmP8US5KSXMm3-jYiiprzX0hbDvmOWWH4Uu3MZ7va6AsWgtn8x2dh6fZVIMXe2hS_X5g44xRVjJ-H3pY0YF6UXMrBTQHWYF7OjS41nX8rb8Bx3D_rgFn4E7UpzrrTgMvvYAB7buKtwd_xXf0Tu28BbLHBgrdywuL2iCdRFvJ3u_DV4cXp5mBT6mqahl2X_I1nqAVzgmyrVoJ6UgHtK-9SPN5Ah-59H82_aFIbYERRydzvP6Qbv6BFOa0IoPX-Rx61ZVDXX_Akcla7ooKyBsY0oXKnj5kUeV3Cl6Ca_TXs_lpuvjsXk9A9wYLydCMVtCXOA6UIuLVqvQ7coNNtXreIpClHXAR49ZJulD5fJp58lGah-_ItpuiArH0eAOEB6nv48hofIOGtGyn3mVTLN-OxMG9uGqcWLxSRVgcttt0xgR3XYjSR=w192-h38-no?authuser=0)

With the above equation we can for instance calculate the curvature of Earth. We know that the circumference of Earth is approximately 40,000 kilometers, and the angle of a full circle is 2π. So we have _k_ = _θ_/_L_ = 2π / 40,000 ≈ 0.000157 radians/km. So if I walk a distance of 1 km, I have changed my angle by about 0.000157 radians.

Since curvature is proportional to the position of the steering wheel of a car we can make an observation: when driving a car, it's impossible for us to instantly turn the wheel to a new position. It always takes a second or a fraction of a second to turn the wheel. We can also imagine what would happen if we were to attempt to turn the wheel instantly - it would be a very jerky ride and we would probably end up losing control of the car. This gives us a second design criteria: The curvature of the road should be continuous, to allow for smooth turning of the wheel.

### Transition curve
In order to allow for a smooth turning of the wheel, engineers use transition curves at the beginning and the end of the curve. Those are curve segments where the curvature gradually increases or decreases. If the change in curvature is linearly proportional to the length of the transition curve, the transition is a segment of a [clothoid, or Euler spiral](https://en.wikipedia.org/wiki/Euler_spiral). 


