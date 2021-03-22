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

![Continuous tangent](https://lh3.googleusercontent.com/u6mA3-JOAdgi8FJ_V9qUH2IUGgnWlPiH2E067T3bo2dxujfz95FEKyMtJZP6LaAoxh9m9NQP11mxBxdWcJJEYqm_b7TOIv-ZkJzU864o3Vij7QP0J51SgMPUbijQ3Lmpx7Df2Z5xRyqDiU5uk0-ISFNK-iPOTNO8UjYpM27nExchPCgoBA9VbcB6bOToWEVLFIJG9luoj880M--XlUCyJh0GiZhgl1aMrwMlY_ABWl_8RIaygufh2EV54vWS0sDa1ZRbS8kmYBBlbqee97UKNWtprQbCH0nv7MR-nEkb9zTT4zxT6FHWOotFvKkGNPXq0qTx_7tjW1hyHLS1mrEOu1eXtlbktP6VadxXHeWxxarT9d3Bn3kxgqNmY16xCqe-oitxTsKQnD90zMj6SFqbdVzZya_yBQKkisfD1xCwNwAPlZbl0jLPWAxQYqVCA8QAG4ids5crXW6oDtr5JQ7OsRP6Eooz72mbFSRvI2UBk2bI-zNn3t0OIGeu_ioi15VcsZijb8Cq44CED2wRJYGlPQetN47MXD8t_g6L_VQZGwK2N0mkacilfvZVvZv-xRrZeRQ1egksXYEAgSJ9tA0lL-b5EK7ACYsMekh0GxC_DwP5BR7OPnofDOLrmbkT-om24cEao8wK9vMhLn2PAUJAjiszSyxLa8cq7V9IUfrEUwL_KPB4OvHATPn1v0SA2oGExmDahEcBltO2oZKQterIy3pg=w800-h450-no?authuser=0)

Now that looks much better! Now we have connected all the tangents together. If we look at the graph we can note that the curves adds a linear transition between the segments. The steepness of these transitions is called the curvature. A steep transition has a high curvature and a shallow transition has a low curvature. More on this in the next chapter.

### Radius and curvature

One way to describe a curve is to talk about the radius of the curve. Imagine the curve as a circle segment, the radius is then the distance from any point along to curve to the center of that circle. Alternatively we can talk about the curvature, _k_, of the curve, which describes the rate at which the curve bends. For roads, curvature is often a more intuitive term than radius, since there is a direct relationship between curvature and the position of the steering wheel. When angle is measured in radians (2π radians = 360 degrees), the arc length _L_ of a circle segment is equal to the radius, _R_, multiplied by the angle _θ_. We can shuffle some terms around in this equation and we end up with _θ_/_L_ = 1/_R_, i.e. the rate of angle change per curve length is equal to the inverse of the radius. This rate of angle change is what we define as curvature, _k_, and that means that the curvature is equal to 1/_R_.

![](https://lh3.googleusercontent.com/Zjk5jbCBKRgOo2fvI1dKU8Y0p4Sr3NWH5wd9OJOARGiuYUAIN90XcCmpBx9HBjOfg-G3-LAat93N268bmIzHnWhm5XVgl7BD6HRPozUberXUw0pYjix1HljxrYk3-9bNJAxNotPu6zL3Acp7713-i2_QXE0vUbvGsk7XAqKRoT6Q8eoNWKbJEejF8eZLLpLRQkuxZuOjc30XCmFwBIWYFTKaOnvudr_S3Fy59KesMftmKvq0oE0OO6OXJD7svuW_UmIcdOaqI3J3nZNLVrbH6wHd8CekkC-5JT9K43bGmP8US5KSXMm3-jYiiprzX0hbDvmOWWH4Uu3MZ7va6AsWgtn8x2dh6fZVIMXe2hS_X5g44xRVjJ-H3pY0YF6UXMrBTQHWYF7OjS41nX8rb8Bx3D_rgFn4E7UpzrrTgMvvYAB7buKtwd_xXf0Tu28BbLHBgrdywuL2iCdRFvJ3u_DV4cXp5mBT6mqahl2X_I1nqAVzgmyrVoJ6UgHtK-9SPN5Ah-59H82_aFIbYERRydzvP6Qbv6BFOa0IoPX-Rx61ZVDXX_Akcla7ooKyBsY0oXKnj5kUeV3Cl6Ca_TXs_lpuvjsXk9A9wYLydCMVtCXOA6UIuLVqvQ7coNNtXreIpClHXAR49ZJulD5fJp58lGah-_ItpuiArH0eAOEB6nv48hofIOGtGyn3mVTLN-OxMG9uGqcWLxSRVgcttt0xgR3XYjSR=w192-h38-no?authuser=0)

With the above equation we can for instance calculate the curvature of Earth. We know that the circumference of Earth is approximately 40,000 kilometers, and the angle of a full circle is 2π. So we have _k_ = _θ_/_L_ = 2π / 40,000 ≈ 0.000157 radians/km. So if I walk a distance of 1 km, I have changed my angle by about 0.000157 radians.

Since curvature is proportional to the position of the steering wheel of a car we can make an observation: when driving a car, it's impossible for us to instantly turn the wheel to a new position. It always takes a second or a fraction of a second to turn the wheel. We can also imagine what would happen if we were to attempt to turn the wheel instantly - it would be a very jerky ride and we would probably end up losing control of the car. This gives us a second design criteria: The curvature of the road should be continuous, to allow for smooth turning of the wheel.

Let's take a look on our road again, this time plotting its curvature in yellow.

![](https://lh3.googleusercontent.com/z-NozJugO3UNZWwBVHPiGOHXN1cPo6lMXhXJHsvxgq9pTISBUEf9WPLCpcfmzDW9uNFXgVXM9qHzW7AGd-oghV8v_WhTeV6g6WPtG-tgODahLSCchLhH_i0spGd-6hUGuoEb0tYIZv3tSflXeMU8BLq4AYFvqp7oW-Ap7uzxV4ro_QOfh0sBDLXH0xwWMyeuXcaCRNphHLMidR7vTlNz8RKiwBWNcc9mCHsJpM5IvsU7KJdmx8OcCqblRb7E7MUS8pTrlCTmtTtd5BJT4kwOOXDdlnforT5R0uKI4GLB050HiDCD_zt810UH2ajoERmHflLN_01LHNoy5JqqUvU8KkjExUZkuJpb3UamtkdzR460UIufkwdTkFzLGNWxTbFQGDPaq34RivXEpmv3aszwxR1lo3gC7Fcp2h-5fkMwUN02NM0ZZYQ1hxHRcn_lwALp8dDlytfrRtTTIcvf5qXVQNlttok1RAbAxD7R-CC7viwHtPXvLtF7igNKvZlDX1LAO_VmfkALTWPPVTF30hn_rp3PsZg4IgnAuyomr_b6dvQCocghstdsjgXORv58XZ0OPM-UGgaLQOqq4Fsd215SeJo_ocQSRHJgNdDSPDGdViY7fmeGFeNMHyPUwUocTYSntz7ALJxh_fPOZzQL0SmYzrFK4Ge5IgKCB471FIL_vxdzbgTdsGHyYTN3csLvhkP7O8E2xrvC8nsOHpUlX2aYtz6m=w800-h450-no?authuser=0)

The curvature of this road is clearly discrete. In order to connect the curvature and make it continuous we need to use transition curves.

### Transition curve

A transition curve is a spiral segment with a gradual change in curvature. Transition curves can be used to connect straight segments to circular curves, or to connect circular curves of different curvature. If the change in curvature is linearly proportional to the length of the transition curve, the transition is a segment of a [clothoid, or Euler spiral](https://en.wikipedia.org/wiki/Euler_spiral). Such a spiral is equivalent to turning the steering wheel of a car at a constant rate.

Consider the graph below, in which the curvature of a corner is plotted. First we have a straight, where the curvature is 0. Then we reach a transition curve where we start turning the wheel at a constant rate until we reach the circle segment. We hold the steering wheel at that position until we reach the transition curve at the other end, where we gradually turn the wheel back to its neutral position. A fun fact is that the total curve angle is equal to the size of the shaded area.

![](https://lh3.googleusercontent.com/xcsioTnn0SiJI5AQaY7lHbYfilu-LFTc3EFgWUl2OQAVwjIu-G-V38j5wAbf8qM2l6mOTcP7irUzM-9LX49MliimCAAnMNvHb1r6ohJb1mfBstgkWI0-ilVwN5edTRnBkih0JYA1wsL9tECZkpOcWG0YBMlfY6-5oMHOay8cFYUA7o_9FxoDIZvLMm_3LspQT_88EHpnKxnYWD5_y1NUONw6qOKHGnGugrD9YztOHnViwTN_X8EDwTfH1Em3vgi7p91Az_aOHBwZWBmR3yS22WgegJEUoGbsGJycYnKxIiR-74ri-d_B6yoCnTUypnlZMGPnvp3UN0QDPcYqHzuj29z7_27hCqluV7G7OnoaLTrHBsc4w0efmukB5fsFCEfk_A4JnSf7CKhLXsD-E9GxphePFPQHHoj43M-GLwvyQeY0IR2BZDR_zjWjthRFGDrWe9qG7ygDUYbJHSWGXvyDTi9csOWbLZHewSoIM7OAZul_3baaQ-roY5jQvSUEM4mUS6Epx8Chhop4NzIRPh7EhksYBj_MfS7TyN-GlSz7AcT2ENBxL2AkVGxNGs-wLoKpMB73QEqSfv3bRbdMje0sg7segopvo8VEw3Qf0Gg9APwCOkC53kOgBFnE-TKh6qJjIpa99_O4c-N7PMPXH5-n-rDfh2dTSGoE0_schztPqjdho689sVoc8EVaDgRpSHudr1u1loGifaKe5dims0I7-lzh=w800-h450-no?authuser=0)

Constructing clothoids (or other transition curves for that matter) by hand is a bit tricky since it requires a lot of calculations to be made. It's a lot more convenient to let a script do all the calculations for you, which is why I decided to create the CurveBuilder. Let's see what happens with our road when we build new curves with this script:

![](https://lh3.googleusercontent.com/ZGITMxOl6c34k4jbqVkJt_012kzje38wx6gkWhqjRWMWi-wQMV8mz_vfMyp7MaL5l3sqsqBJxzWU7kYubY_C5mPySl7QranvoaC-_RkKz7V46yUg-wjXm3NznRLmdWsqIE2Xky2YECrRI4nhvDq4wuE2gxYuel3RjSbS1YhkDYvWJRJBYWy_JuraDx64ZRJnMsxA3-8gbHSZ_lnNMXjwTyhNagQHDqkjWNiPy60ns_tFVMR15uD4VZpVaCL7lFmkcm2ciMTcIYWuSX9i92VHeA5rFT1Wy0abTqUojgI1nA2HLTfhtPnxqVEaByUimkY873wqo7f-cXNvQ_e4bo03ihQQQ_XoNIlwknVEEz8JaohwZPlDfg6GD0NRH8HBm-e-KSVvy04VX3b7lRlMa2FvmjbXzelMAzeuB28bPjozJiF6ZlSwQ4y2WUjk7YvH0M343CoKGxQ7vCPI-5GT50sRGO-zQusI9Ey3xMlvy1OJc3O1W7zpEgs2tm-gM57VRBqA2dPVHKDadW7n3eBu-dUMDzaZNOFItm71nsokmIJU8b5WGUqEvramJ0QnAxJMKq3x0U42qi3wVeUC04bnH8GRCsGTYbWErF_CsAI5efbU2mSUZI_-8brBKbj5vel-S7LDV3USsg3w4vpsU7sZfbb6gw18wbuh_q-Z9YnaBIqrnDo1vs2hhX17uKXyGXGcg9HYaiMl_6ZLx7R4amHLHDHxaj4d=w800-h450-no?authuser=0)

At first glance it doesn't look very different from the previous version of the road, where we just had circular curve segments. If you look carefully though you should be able to see that the road does appear to be smoother and that it's really hard to pinpoint where a straight ends and a curve begins. Looking at the plotted curvature we can see that it's now continuous. The differences are easier to notice if we take a closer look on a curve, in this case an S-curve:

![](https://lh3.googleusercontent.com/VVGntwHiibPoxqKtWbqr1DJsfcJxAr-SyaRzM2PIod0Al3Yz10sVyHcWGf6mf77RsauIOt5s9jitZ2fsNJfVW5Wce_cPMoDW_jWb69cnrNCD6MISIlh5o6C4xDKZMi-NNSy6_Mtys2kO15Hw9NlGUKiFohrk4BodO8V2zgXZ2hzkCIcDS7PRY6VSE5JsmpvQwK4lVXuQkeociqyk1M-06Z_0YBlx9llUtyrWVMTVoM-wCNcsoLui7f7eXCsYKNp8SIwvy1p8vDLUad3ZasPkcj2vBAgqYIEHBcCNBV_JIdquXc4sdNnOXZ8bXMl-fdSlHmreJ_5VmzIQAKVauVAmKvbWtttR6k_AvP2cyRf2fNa7UyP7o1oQYqd47Asp9-Sh4a0XmS4b3QrLoOb_S-FtUKa_IyxAWnxPxq4BIwLsbJo0XC4g9_8CrX8QDDBV2XMmOWpoEnjNkiz2ooBvkzm5nX_ByKC4UqApdW6k1AiHsyt6YJsMndoflRIKX58YA3RnUeUYZM9bXxnVRfi8TOmHiBuJR1qGLnpnhiFtHFDoY6hegE9CcAao6-Z2pCUqV7n8ndinGrnKiqA1fXp-2npziyI1cMGK_Ao2Vhs0GDju5EcKyY4QNotosR8v4hYEa-E9i48N0BkPfVotuJZWVtmkyRWIUA9rBxOX705jwRYyvsyDE_6-CRjMrf1sVGXLZR_LCMCFOQvS5xL57hrsx94cwy3W=w800-h450-no?authuser=0)

![](https://lh3.googleusercontent.com/ARsthXoY-omnX67aA--7nVee0SPszOd16MNLqnRNKxgqOV6suGhonR1eapOnPWJ_qzCOqDIgCORsCtAnmuhS_7dVo3Pe7c0HMgz1H-06aU-ocPNF9CcWKEre8NEMeqbL1Eotv0BKamhGf3cGlB744rhEja59KjWA3JSD29p6tJX-5LGZdr8Hdt1phj-kybcjb3Dm5kTeIR6dxkXcsyyef4GvxatVOo2ClKc2ffggjjFbqIHZKC1RWTVDfI4kgO4Kk_nMinzxosfN1Uj0Ig1RXAMO2ouhzerKckqIr_RxsRk-acBSais9ZS7zhKETrz7kFcRVByMpXb1-B61xU0YxvGPGFr3rJy3iNh762NPc6zOFdwkDO-NDnJIwWRvHOrHo0h_R3anz881ztPheSMMWtSUifOhBfk6BoD3DYxAlrKReIgCrlOevHxVrTWKENomcNVz96xFyAjAspFQ2hp0KxObxL3JtuKQvhDylwLPxWDBPyMjQU2IbfPdaBvNSJ4m1xC0tQZOOmABZbnOxPXYRiOIHa_c1juqdjpO716AHWWF5bqsdvZ0AXNpK358rgxMuO-xg50NhFLj-MiQjOTH-PXaB97AyPk28t1QFKa5uURynoTc5pDT-gFU8a-z6UO8i5vXr1JHDlngF0sSurKpstlloFXSixpkr3PU-jCkxmG8zcYuKwfPGvEPy9QKvLA0un-rGmK7hF0OBO8O3zExI2hCL=w800-h450-no?authuser=0)

### Road safety
While transition curves allow the driver to turn the steering wheel at a steady rate, there are also some safety issues with transition curves that limits their use. The first issue is that the transition curve require more space than an ordinary circular curve, which means that if the available space is limited, the only way to fit the transition curve is to reduce the radius of the corner, and the smaller the radius the greater the risk of an accident.

The second issue is that if the transition curve is long, it's hard for a driver entering the corner to estimate how sharp the curve will eventually get and as such there is a risk of the driver carrying too much speed into the turn. For those reasons, roads are generally limited to relatively short transition curves, something which is reflected in the CurveBuilder script.