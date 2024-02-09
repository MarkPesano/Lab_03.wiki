# Goal

The goal of this lab is to use the Euler method to model system that are changing with time. If we can describe how the system changes with time, then we can determine how the system changes by stepping it forward in time using tiny intervals of time. This is the basic idea behind the Euler method.

# Background
In order to complete the lab, we discussed as a class that an ordinary differential equation is a certain type of a differential equation. A differential equation is an equation that is dependent on two different variables and relates to the derivate of both variables. An ordinary differential equation is a differential equation that depends on only one variable and relates it to the derivative of that variable. We needed to understand what an ordinary differential equation was in order to understand Euler's method. Before we talked about Euler's method, we mention the Taylor expansion series. The Taylor expansion series is an infinite sum of terms, where each exponent is greater and greater as a function. The Taylor expansion is helpful because it is a great tool to approximate. The general form of the Euler's method is the derivative of on variable(y) over the derivative of the other variable(x)(dy/dx) = to the ordinary differential equation. This is useful because we can visualize this function on a graph and compare it to the normal curve of the ordinary differential equation.

# Overview
Describe how we apply the Euler method to approximate how the number of Uranium atoms declines as a function of time.
We applied the differential equation to describe how the number of uranium nuclei survive as a function of time by taking the derivate of the number of nuclei present(n) and the derivate of the half life of the nuclei(t). That differential equation is the Euler's method which we can then substitute into the Taylor expansion series equation. First, We start with the Euler's Method equation  
$\frac{dN}{dt} = - \frac{N}{\tau}$

The derivation is below.

1. Separate variables
$\frac{dN}{N} = - \frac{dt}{\tau}$
2. Integrate
$\int_{N_0}^N \frac{dN}{N} = - \int_0^t \frac{dt}{\tau}$
$ln(N/N_0) = -\frac{1}{\tau} t$
3. Raise each side to the exponential
$e^{ln(N/N_0)} = e^{-\frac{1}{\tau} t}$
$N/N_0 = e^{-\frac{t}{\tau}}$
4. This gives the analytic solution to how the number of nuclei changes with time:
$N(t) = N_0 e^{-\frac{t}{\tau}}$

We could solve it analytically, but the lab shows a clear image to examine how numerical values effect our results. So, we substitute the Euler's method into the Taylor series expansion 

$N(t + Δt) ≈ N(t) - \frac{N}{\tau} \Delta t$
Describe does the time step in the Euler method affect the accuracy of your results. Include the graph that illustrates how the time step affects the accuracy of your results.
To start our code, we wrote the function Initialize that takes in the values of initial number of nuclei(n0), the decay half-life of the nuclei(tau), how long to calculate N and time (tmax) and the time step to use for advancing the system(dt). The function initialize calculates nsteps=(tmax/dt) and assigns arrays to time and number of nuclei which is nsteps long.
```
# write function initialize here
'''The function intialize takes in the inputs and calculates nsteps as an integer
, then it sets up both of time and number of nuclei as arrays'''
def initialize(N0,tau,tmax,dt):
  nsteps = int(tmax/dt)
  #defining arrays initially set to zeros
  t = np.zeros(nsteps)
  n_nuclei = np.zeros(nsteps)
  n_nuclei[0]=N0
  return t,n_nuclei
```
We then wrote a second function that implements the Euler method, called calculate. The function takes in the values of time array(t-from Initialize), the nuclei array(n_nuclei-from Initialize), dt and tau. The function calculates the Euler method, and returns the values of time and the number of nuclei. 
```
# write your calculate function here
def calculate(t,n_nuclei,dt,tau):
  for i in range(1,len(t)):
    n_nuclei[i] = n_nuclei[i-1] - n_nuclei[i-1]/tau * dt
    t[i] = t[i-1]+dt
  return t , n_nuclei
```


