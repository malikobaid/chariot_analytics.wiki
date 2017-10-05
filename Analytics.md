# Analytics
The analytics 

\begin{align}
gcost & = 0.031 & \text{gas price in pence per kWh}\\
ecost & = 0.1146 & \text{electricity price in pence per kWh}\\
r_e & = 2500 & \text{power of heater in W}\\
\text{SEDBUK Rating} & = 0.9 & \text{(Seasonal Efficiency of Domestic Boilers in the UK) Rating}\\
r_h & = SEDBUK Rating * r_e & \text{heater thermal output}\\
\theta & = 90 & \text{leakage rate (W/K)}\\
O_h & = \begin{cases}
               s1 & = 6:00 & \text{to} & 9:00 \\
               s2 & = 20:00 & \text{to} & 23:00 \\
            \end{cases} & \text{time slots heater is on}\\
C_{air} & = 1000 & \text{heat capacity of air inside home (J/kg/K)}\\
m_{air} & = 1205 & \text{mass of air inside home (kg)}\\
T_{set} & = 20 & \text{Thermostat set point}
\end{align}