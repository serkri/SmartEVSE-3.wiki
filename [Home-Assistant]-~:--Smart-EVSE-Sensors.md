```
rest:
  - authentication: basic
    username: "guest"
    password: "guest"
    scan_interval: 60
    resource: http://10.0.0.36/settings
    sensor:
      - name: "smart-evse-temp"
        value_template: "{{ value_json['evse']['temp'] }}"
        device_class: temperature
        unit_of_measurement: '°C'
        state_class: measurement
      - name: "smart-evse-mode"
        value_template: "{{ value_json['mode'] }}"
      - name: "smart-evse-charge-current"
        value_template: "{{ value_json['settings']['charge_current'] / 10 }}"
      - name: "smart-evse-override-current"
        value_template: "{{ value_json['settings']['override_current'] / 10 }}"
        
    binary_sensor:
      - name: "smart-evse-connected"
        value_template: "{{ value_json['evse']['connected'] }}"
        device_class: plug
```