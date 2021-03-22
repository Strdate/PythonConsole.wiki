This page is under construction

# CurveBuilder
CurveBuilder is a Python tool for designing road curves and railroad curves according to real world design constraints, including transition curves. By designing the curves according to real world standards, the road in the game can get a more realistic appearance. This tool is most useful for highways, countryside roads and railroads. For access roads inside a city it can be tricky to fit the curve if there is not a lot of space available.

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
A central term in road design is continuity: a well designed road should be continuous, in several aspects. The most fundamental of these aspects is the location of the road, because we obviously don't want a road with gaps in it. A road that abruptly ends at one point and then starts again at the other side of the town is not a very useful road. In order to get from A to B we need to road to be continuous, so that we can follow it all the way. As obvious as this is, it is still worth mentioning as an introduction to the concept of continuity.

![A discrete road](https://www.gtplanet.net/forum/media/discrete_road.72515/full)

The image above is an example of a road that is not continuous. The opposite of continuous is called discrete, so we can say that the road above is discrete in location. To make this road continuous in its location, we simply need to connect all the individual pieces.

### Tangent
Let's connect all the individual pieces together and then take look at the tangent of the road, which can be thought of as the direction of the road. The image below has a graph added on top of it where the tangent of each road segment is plotted. Segments that are pointing upwards are plotted high on the graph, while segments pointing downwards are plotted low on the graph.

![Road tangent](https://www.gtplanet.net/forum/media/discrete_tangent.72516/full)

Looking at the graph, we can see that the plotted lines are discrete (not connected to each other). This indicates that the tangent of this road is not continuous. If we look at the shape of the road we can see why this is the case: we have just put together straight road segments and the direction of the road changes abruptly at each connection. Intuitively we realise that a car driving along this road would have to drive very slowly across these connections. Fortunately there is good invention that lets us increase the speed of this road, and that is to add curves. Let's do that and see what happens.

![Continuous tangent](https://www.gtplanet.net/forum/media/continuous_tangent.72511/full)

Now that looks much better! Now we have connected all the tangents together. If we look at the graph we can note that the curves adds a linear transition between the segments. The steepness of these transitions is called the curvature. A steep transition has a high curvature and a shallow transition has a low curvature. More on this in the next chapter.

### Radius and curvature

One way to describe a curve is to talk about the radius of the curve. Imagine the curve as a circle segment, the radius is then the distance from any point along to curve to the center of that circle. Alternatively we can talk about the curvature, _k_, of the curve, which describes the rate at which the curve bends. For roads, curvature is often a more intuitive term than radius, since there is a direct relationship between curvature and the position of the steering wheel. When angle is measured in radians (2π radians = 360 degrees), the arc length _L_ of a circle segment is equal to the radius, _R_, multiplied by the angle _θ_. We can shuffle some terms around in this equation and we end up with _θ_/_L_ = 1/_R_, i.e. the rate of angle change per curve length is equal to the inverse of the radius. This rate of angle change is what we define as curvature, _k_, and that means that the curvature is equal to 1/_R_.

![](https://www.gtplanet.net/forum/media/curvature.72512/full)

With the above equation we can for instance calculate the curvature of Earth. We know that the circumference of Earth is approximately 40,000 kilometers, and the angle of a full circle is 2π. So we have _k_ = _θ_/_L_ = 2π / 40,000 ≈ 0.000157 radians/km. So if I walk a distance of 1 km, I have changed my angle by about 0.000157 radians.

Since curvature is proportional to the position of the steering wheel of a car we can make an observation: when driving a car, it's impossible for us to instantly turn the wheel to a new position. It always takes a second or a fraction of a second to turn the wheel. We can also imagine what would happen if we were to attempt to turn the wheel instantly - it would be a very jerky ride and we would probably end up losing control of the car. This gives us a second design criteria: The curvature of the road should be continuous, to allow for smooth turning of the wheel.

Let's take a look on our road again, this time plotting its curvature in yellow.

![](https://www.gtplanet.net/forum/media/discrete_curvature.72514/full)

The curvature of this road is clearly discrete. In order to connect the curvature and make it continuous we need to use transition curves.

### Transition curve

A transition curve is a spiral segment with a gradual change in curvature. Transition curves can be used to connect straight segments to circular curves, or to connect circular curves of different curvature. If the change in curvature is linearly proportional to the length of the transition curve, the transition is a segment of a [clothoid, or Euler spiral](https://en.wikipedia.org/wiki/Euler_spiral). Such a spiral is equivalent to turning the steering wheel of a car at a constant rate.

Consider the graph below, in which the curvature of a corner is plotted. First we have a straight, where the curvature is 0. Then we reach a transition curve where we start turning the wheel at a constant rate until we reach the circle segment. We hold the steering wheel at that position until we reach the transition curve at the other end, where we gradually turn the wheel back to its neutral position. A fun fact is that the total curve angle is equal to the size of the shaded area.

![](https://www.gtplanet.net/forum/media/curvature_graph.72513/full)

Constructing clothoids (or other transition curves for that matter) by hand is a bit tricky since it requires a lot of calculations to be made. It's a lot more convenient to let a script do all the calculations for you, which is why I decided to create the CurveBuilder. Let's see what happens with our road when we build new curves with this script:

![](https://www.gtplanet.net/forum/media/continuous_curvature.72510/full0)

At first glance it doesn't look very different from the previous version of the road, where we just had circular curve segments. If you look carefully though you should be able to see that the road does appear to be smoother and that it's really hard to pinpoint where a straight ends and a curve begins. Looking at the plotted curvature we can see that it's now continuous. The differences are easier to notice if we take a closer look on a curve, in this case an S-curve:

![](https://www.gtplanet.net/forum/media/comparison.72508/full)

![](https://www.gtplanet.net/forum/media/comparison2.72509/full)

### Road safety
While transition curves allow the driver to turn the steering wheel at a steady rate, there are also some safety issues with transition curves that limits their use. The first issue is that the transition curve require more space than an ordinary circular curve, which means that if the available space is limited, the only way to fit the transition curve is to reduce the radius of the corner, and the smaller the radius the greater the risk of an accident.

The second issue is that if the transition curve is long, it's hard for a driver entering the corner to estimate how sharp the curve will eventually get and as such there is a risk of the driver carrying too much speed into the turn. For those reasons, roads are generally limited to relatively short transition curves, something which is reflected in the CurveBuilder script.