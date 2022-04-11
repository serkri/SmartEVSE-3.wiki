# Home Assistant - Battery Integration
### Prerequisites
- Smart-EVSE with firmware v1.2.0-serkri-v3 or higher
    - WiFi enabled and working
- Battery charge and discharge amperage data in HASS
- Node-RED add-on

### Installation
Note: This is an installation that will prioritise a configurable amperage to the home battery
Note: The flow and calculation can be altered to change this behaviour (e.g. give full solar to EV first or home battery)
- Import Node-RED flow: https://github.com/serkri/SmartEVSE-3/blob/master/integrations/home-assistant/HASS-Node-RED.json
![image](https://user-images.githubusercontent.com/36994651/162726905-2c1d0b32-eb29-442a-a3f6-6177a3afbd08.png)
- Change entities in the red boxes
     - HTTP Request: Redirect the hostname/ip to your Smart-EVSE
     - Battery Charge/Discharge: The entity containing battery charge data in WATT (Positive: Charging, Negative: Discharging)
     - Battery Level: Battery percentage (0-100%)
     - Voltage: This is a HASS sensor to get the actual voltage to calculate the amperage properly (See code snipper below)
     - Battery Reserve: A helper sensor can be setup to give the home battery a minimum ampere as priority solar charge
![image](https://user-images.githubusercontent.com/36994651/162729117-03e8cd3b-96ea-47bc-a7dd-ff3f918b238c.png)


### Voltage Sensor Example (Huawei SUN2000):
```
energy_voltage:
    friendly_name: "Energy average voltage"
    value_template: >
    {% set F1_V = state_attr('sensor.sun2000_8ktl_m1', 'phase_A_voltage') %}
    {% set F2_V = state_attr('sensor.sun2000_8ktl_m1', 'phase_B_voltage') %}
    {% set F3_V = state_attr('sensor.sun2000_8ktl_m1', 'phase_C_voltage') %}

    {{ ( (F1_V + F2_V + F3_V ) / 3) | round(0, 'ceil') }}
```

