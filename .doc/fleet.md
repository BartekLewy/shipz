[← Back to Index](../README.md)

## Fleet management

The fleet management system calculates the cost and duration of moving ships between different locations in the
universe. The universe is organized hierarchically into galaxies, systems, and planets, where each coordinate is
represented as (galaxy, system, planet).

When a fleet is dispatched, three key calculations are performed:

1. **Distance Calculation**: Determines the spatial distance between the origin and destination coordinates based on
   whether the movement is between different galaxies, systems, or planets.

2. **Flight Time Calculation**: Computes how long the journey will take, considering the distance, the speed of the
   slowest ship in the fleet, the selected speed percentage (10%-100%), and the universe speed multiplier.

3. **Fuel Consumption**: Calculates the total deuterium fuel required for the journey. Each ship type has a base
   consumption rate, which is then adjusted by the distance traveled and the flight time. The fuel cost increases
   quadratically as speed increases - flying faster requires exponentially more fuel.

The formulas below detail how each of these values is calculated.

### Distance between coordinates formula
$\text{distance} =
\begin{cases}
20000 \cdot |g_1 - g_2| & \text{if galaxy is different} \\
2700 + 95 \cdot |s_1 - s_2| & \text{if system is different} \\
1000 + 5 \cdot |p_1 - p_2| & \text{if planet is different}
\end{cases}$

### Fuel consumption formulas

$\text{totalConsumption} =
\sum_{ship}
\left(
\text{baseConsumption}
\cdot
\text{distance}
\cdot
\left(
\frac{\text{flightTime}}{35000}
\right)^2
\cdot
\text{shipCount}
\right)$
### Flight time formula
$\text{flightTime} =
\left(\frac{35000}{\text{speedPercent}}
\cdot
\sqrt{ \frac{10 \cdot \text{distance}}
{\text{slowestShipSpeed}}
}+ 10 \right)\cdot
\frac{1}{\text{universeSpeed}}$

[← Back to Index](../README.md)
