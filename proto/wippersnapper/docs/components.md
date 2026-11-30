# components.proto

This file defines the API for bulk component initialization, modification, and teardown. Currently only bulk initialization (`Add`) is defined. It is used when Adafruit IO's Autoconfig (magic.json) configures a board, and during check-in.

## Architecture Overview

- **B2D (BrokerToDevice)** - Sent via `ws.signal.BrokerToDevice.components` (field 22)
  - `add` - An `Add` message containing one or more components to initialize

There is no D2B envelope. Each component reports its own result through its module's D2B messages (e.g. `ws.i2c.D2B`, `ws.digital.D2B`).

`ws.components.Add` is also used by `ws.checkin.Response.component_adds` to deliver pre-configured components during check-in.

## Message Details

### Add

Contains separate repeated fields for each component type. Each entry is the component module's own `Add` message.

```protobuf
message Add {
  repeated ws.digital.Add digital_adds     = 1;
  repeated ws.analog.Add analog_adds       = 2;
  repeated ws.servo.Add servo_adds         = 3;
  repeated ws.pwm.Add pwm_adds             = 4;
  repeated ws.pixels.Add pixels_adds       = 5;
  repeated ws.ds18x20.Add ds18x20_adds     = 6;
  repeated ws.uart.Add uart_adds           = 7;
  repeated ws.i2c.Add i2c_adds             = 8;
  repeated ws.display.Add display_adds     = 9;
  repeated ws.expander.Add expander_adds   = 10;
  repeated ws.telemetry.Add telemetry_adds = 11;
}
```

## Sequence Diagram

```mermaid
sequenceDiagram
autonumber
participant IO as Adafruit IO
participant Device

IO->>Device: ws.signal.BrokerToDevice { components: { add: { ... } } }
Device->>Device: Process digital_adds[]
Device->>Device: Process analog_adds[]
Device->>Device: Process i2c_adds[]
Note over Device: ... process remaining component types ...
Device->>IO: Per-component D2B responses (if any)
```

## Example

```
ws.signal.BrokerToDevice {
  components: {
    add: {
      digital_adds: [
        { pin: "D13", gpio_direction: D_OUTPUT }
      ],
      i2c_adds: [
        { device_description: { device_address: 0x77 }, device_name: "bme280", device_period: 60.0 }
      ]
    }
  }
}
```

## Related Documentation

- [signal.md](signal.md) - Top-level message routing
- [checkin.md](checkin.md) - Check-in, which also carries `ws.components.Add`
- Individual component docs for `Add` message details
