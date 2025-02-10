## Calibration

> [!CAUTION]
> Changing the calibration coefficients can significantly impact the device's operation and can damage equipment. READ THIS GUIDE CAREFULLY.

It's possible to calibrate some voltage and current parameters reported by the inverter using modbus, this might be useful if the values reported by your inverter do not match the values measured in real life.

Changing the calibration coefficients will affect on the device's operation, so it's important to be careful and to understand what you're doing. For example, if you miscalibrate a voltage parameter, it might output a higher voltage than what it is configured to, which could lead to damage to your batteries or other equipment. Use this feature at your own risk.

### Calculating the coefficient

Each calibration coefficient is a 16-bit integer ranging from 13107 (0x3333) to 19660 (0x4CCC), with 16384 (0x4000) being the middle value and represents the default value. However, if the device was never calibrated it will report -1 (0xFFFF) instead.

The formula to calculate the calibration coefficient is:

```
new_coefficient = (measured_value / reported_value) * current_coefficient
```

Where:
- `measured_value` is the value you measured in real life.
- `reported_value` is the value reported by the inverter.
- `current_coefficient` is the current value of the calibration coefficient, or 16384 if it was never calibrated.

#### Example

Let's say you measured the battery voltage and it was 52.5V, but the inverter is reporting 53.0V. The calibration coefficient would be:

```
coefficient = (52.5 / 53.0) * 16384 = 16229.433962264151
```

Round to the nearest integer and you get `16229`. Set this value in the calibration entity and it should now report the correct battery voltage.

#### Calibrating Over Time

If you have a measuring device that reports to Home Assistant you can use a template sensor to calculate the calibration coefficient over time. This way you can average out the values and get a more accurate calibration coefficient.

The following example shows a template sensor that calculates the calibration coefficient for the grid current reported by the inverter:

```yaml
{% set measured = states('sensor.inversor_current') | float %}
{% set reported = states('sensor.pv1800_grid_current') | float %}
{% set calibration = states('number.pv1800_grid_current_c') | float %}
{{ ((measured / reported) * calibration) | round(0) }}
```