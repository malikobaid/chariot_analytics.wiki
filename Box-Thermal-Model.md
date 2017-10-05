# Box Thermal Model
Define methadology to simulate temperature profile of a house i.e. internal temperature based on external temperature, leakage rate, heater output and set thermostat. Here we use the home thermal model based on the equation:

![eq main](http://mathurl.com/ydyblljp.png)

Here ![eq T](http://mathurl.com/y8nrqgte.png) introduces hysteresis such that the thermostat does not continually cycle at the set point. Given the above equation the evolution of internal temperature is modelled using equation:

![eq temp change](http://mathurl.com/yafywggl.png)

We perform inference of the thermal properties of the home, and the operational settings of the heating system, by defining the parameter vector ϕ given by ϕ=[rh,θ] . We then use these parameters to estimate the internal temperature over the logging period, by initialising our first estimate of the internal temperature to be equal to the first temperature logger measurement ![eq temp](http://mathurl.com/y8nhkvpj.png). We iteratively propagate the thermal model forward, updating the internal temperature estimate given the thermal performance of the home and the real-time control policy of the heating system (using the thermostat setting, the internal temperature and the timer setting to determine rh(t) in each time period). The optimal parameter vector,ϕ is that which minimises the squared error between the estimated internal temperature measurements and those actually recorded by the logger and is given by:

![eq optimisation](http://mathurl.com/y9fursoa.png)
