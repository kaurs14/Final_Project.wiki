**Welcome to the ASTR 5470 Final_Project wiki!**

***

This is a final project for Computational Astrophysics course taught by professor Shane Davis at the University of Virginia. The documentation of the code provides by this wiki.

**N-Body Integrators**

***
The N-body codes is one of the class of programs which simulate motion of compact, massive particles moving under the influence of gravitational attraction. First we start with simple physics; Newton's law of gravity.

$\hat{F_i} = \Sigma_{j\neq i}\frac{-Gm_im_j}{|r_i-r_j|^3} \hat{r}$

In equation 1, $\hat{F_i}$ is the force acting on particle i mass of $m_i$ , G is the gravitational constant and r is the vectorial separation of the two objects. Basically this problem set for non- linear second order ordinary differential equations, where acceleration related with the positions of all the particles in the system. Once we set initial positions and velocities of all particles it exits a unique solution for two bodies and larger N requires numerical integration[1]. However, for better accuracy and efficiency we need to take special care of it. The computational complexity of the N-body system for fixed time steps scales as $N^2$ for all particles in the system. The N-body integrator has different numerical methods such as Euler, Runge-Kutta, and leapfrog to solve a set of N equations. For my computational project I am specifically using Euler and Runge-Kutta numerical methods. All of these methods are available to verify the total energy and total angular momentum need to be conserved in the system.

Firstly, I will use the Euler integration method to approximate the differential equations. The Euler integration method is a first order method where local error is proportional to the square of the step size. This method construct to serves more complex methods. However, if the  step size not chosen carefully, Euler method can lead us less stable and poor solutions. In order to use non linear differential equations I will use Runge-Kutta integration method. This method more accurate than Euler method because it solve diverse classes of equations. Also, Runge-Kutta method is less sensitive to the time steps and initial conditions of the system.

**Tests**
***
My code specifically design to show gravitational interaction between two- body system. First test I checked is time reversible asymmetry of the N-body integrators. In this test forward and backward integrations of the orbit would end up on a same points in reverse time. During my test I figured RK4 integrator is time reversible but Euler integrator is not. In my second test I run if total energy of the system is conserved. In my last test I checked whether total angular momentum of the system is conserved.

**Code Setup**
***
User can use nbody.py file to run the program. This file call functions from setup.py where we stored initial parameters of the code then integrations will run from the integrate.py where both RK4 and Euler defined. Finally, user can able to get output of the functions in the output.py file in the folder.