# display.proto

This file details the WipperSnapper messaging API for interfacing with displays connected via SPI, I2C, parallel buses, or DSI.

## Architecture Overview

The v2 Display API supports a wide variety of display technologies and connection types through a unified message structure.

### Display Classes
- **EPD (E-Paper/E-Ink)** - Low-power bistable displays
- **TFT** - Color LCD displays
- **OLED** - Organic LED displays (monochrome or color)
- **LED Backpack** - HT16K33-based 7-segment/14-segment LED displays
- **Character LCD** - Text-based LCD displays

### Interface Types
- **SPI** - Serial Peripheral Interface (EPD and TFT)
- **I2C** - Inter-Integrated Circuit (OLED, LED backpack, character LCD)
- **TTL RGB666** - 18-bit parallel RGB for Qualia boards
- **i8080** - 8-bit parallel Intel bus for T-DisplayS3/Memento
- **DSI** - MIPI Display Serial Interface for high-resolution displays (e.g., ESP32-P4)

## Supported Display Drivers

Drivers are specified as strings (no proto recompilation needed to add new ones).

### E-Paper/E-Ink Displays (EPD)

| Driver | Description |
|--------|-------------|
| **SSD1680** | EPD controller for monochrome e-paper |
| **ILI0373** | EPD controller (also known as SSD167) |
| **UC8253** | EPD controller for 3.7" displays |
| **UC8179** | EPD controller for 5.83" displays |
| **UC8151** | EPD controller for flexible e-ink (also ILI0343) |
| **SSD1683** | EPD controller for 4.2" grayscale displays |

### TFT Displays

| Driver | Description |
|--------|-------------|
| **ST7789** | TFT LCD controller |

### OLED Displays

| Driver | Description |
|--------|-------------|
| **SSD1306** | Monochrome OLED (128x64, 128x32) |
| **SSD1305** | Monochrome OLED |
| **SH1106** | Monochrome OLED (128x64) |
| **SH1107** | Monochrome OLED |

### LED Backpack Displays

| Driver | Description |
|--------|-------------|
| **HT16K33** | Adafruit LED backpacks (7-segment, alphanumeric) |

### Character LCD Displays

| Driver | Description |
|--------|-------------|
| **MCP23008** | I2C GPIO expander for LCD |
| **PCF8574** | I2C to parallel expander for LCD |

## Message Envelope (B2D)

All display messages from the broker are wrapped in the `B2D` envelope:

```protobuf
message B2D {
  oneof payload {
    Add add       = 1;   // Add or replace a display
    Remove remove = 2;   // Remove a display
    Write write   = 3;   // Write content to a display
    Modify modify = 4;   // Remove + Add in one message
  }
}
```

Only `Add` carries the display's component `name`. `Remove` and `Write` identify
the display by its `InterfaceDescriptor` (the same descriptor sent in `Add.interface_type`),
which is unique per display on a device.

## Display Properties

Common display properties shared across graphical display types:

```protobuf
message DisplayProperties {
  int32 width     = 1;  // Display width in pixels
  int32 height    = 2;  // Display height in pixels
  int32 rotation  = 3;  // Clockwise 90° increments (0-3)
  int32 text_size = 4;  // Text scale factor (1 = 6x8px, 2 = 12x16px, ...)
  bool hide_status_bar = 5; /** Status bar shows by default, pass true here to hide it. */
}
```

## Interface Configurations

### SPI Display Configuration (`DisplaySpiDescriptor`)

SPI EPD and TFT displays share one message, `DisplaySpiDescriptor`. It wraps `ws.spi.Descriptor` from [spi.proto](spi.md) (bus, MOSI, SCK, MISO, CS) and adds the display-specific pins. Both EPD and TFT panels use the single `spi` arm of the `InterfaceDescriptor` oneof; `Add.type` (`DISPLAY_CLASS_EPD` / `DISPLAY_CLASS_TFT`) selects the driver class.

* **spi** - `ws.spi.Descriptor` (bus number, MOSI, SCK, MISO, CS)
* **pin_dc** - Data/Command pin
* **pin_rst** - Reset pin (**optional**; leave empty when not wired, e.g. the eInk Feather Friend has no reset line and self-resets the driver at power-on). May be an IO-expander pin.
* **pin_sram_cs** - SRAM Chip Select pin (**optional**, EPD only, for buffering; leave empty for TFT). May be an IO-expander pin.
* **pin_busy** - Busy signal pin (**optional**, EPD only, indicates when display is ready; leave empty for TFT)

### I2C Configuration

I2C displays use `ws.i2c.DeviceDescriptor` for bus configuration (address, SDA/SCL pins, etc.). See [i2c.md](i2c.md) for details.

### TTL RGB666 Configuration (Qualia Boards)

18-bit parallel RGB pin configuration:

* **pin_r0, pin_r1, pin_r2** - Red channel pins
* **pin_g0, pin_g1, pin_g2** - Green channel pins
* **pin_b0, pin_b1, pin_b2** - Blue channel pins

### i8080 Configuration (T-DisplayS3, Memento)

8-bit parallel Intel 8080 bus pin configuration:

* **pin_d0 through pin_d7** - 8-bit data bus pins
* **pin_cs** - Chip Select pin
* **pin_dc** - Data/Command pin
* **pin_rst** - Reset pin

### DSI Configuration

MIPI DSI displays use dedicated differential pads (not GPIOs) for clock and data lanes:

* **bus** - DSI bus index (0 if only one DSI peripheral)
* **pin_rst** - GPIO pin for display panel reset

## Display-Specific Configs

### EPDConfig

* **mode** - `EPD_MODE_MONO`, `EPD_MODE_GRAYSCALE4`, `EPD_MODE_TRICOLOR` or `EPD_MODE_QUADCOLOR` (what the panel is sold as; mono panels can usually also run grayscale4)
* **properties** - `DisplayProperties` (width, height, rotation, text_size)

### LedBackpackConfig

* **brightness** - 0 (off) to 15 (full brightness)
* **alignment** - `LBA_LEFT` or `LBA_RIGHT`

### CharLcdConfig

* **rows** - Number of rows (2, 4, etc.)
* **columns** - Number of columns (16, 20, etc.)

### DisplayProperties (generic)

Used for TFT, OLED, TTL RGB666, i8080, and DSI displays:

* **width, height** - Display dimensions in pixels
* **rotation** - Display rotation (0-3)
* **text_size** - Text scale factor

## Backlight Configuration

Backlight control is configured in the `Add` message via a `BacklightConfig` field. It supports two modes:

```protobuf
message BacklightConfig {
  oneof backlight_add {
    ws.digital.Add backlight_digital = 1;  // On/off backlight via digital pin
    ws.pwm.Add backlight_pwm           = 2;  // Dimmable backlight via PWM pin
  }
}
```

- **Digital backlight**: Simple on/off control using a DigitalIO pin. Control is sent via standard `DigitalIO.Write` messages.
- **PWM backlight**: Variable brightness control using a PWM pin. Control is sent via standard `PWM.Write` messages.

The backlight pin is configured at display add time (check-in) and then controlled independently through the respective DigitalIO or PWM write paths.

## Sequence Diagrams

### Add or Replace a Display

The same message is used for both adding new displays and updating existing configurations.

```mermaid
sequenceDiagram
autonumber
participant IO as Adafruit IO
participant Device as WipperSnapper Device
participant Display as Display Controller
participant Driver as Display Driver

IO->>Device: B2D { Add }
Note over IO,Device: type: DISPLAY_CLASS_EPD<br/>driver: "UC8179"<br/>panel: "5.83-648x480-mono"<br/>spi: {spi, pin_dc, pin_busy}<br/>config_epd: {mode, properties}<br/>backlight: {backlight_pwm: {...}}

Device->>Display: Initialize Display Controller
Display->>Driver: Load driver and configure
Driver->>Display: Driver ready

alt Configuration successful
    Display->>Device: Display configured
    Device->>IO: Display ready
else Configuration failed
    Display->>Device: Error details
    Device->>IO: Error
end
```

### Write Content to Display

Displays receive text content via the `Write` message.

```mermaid
sequenceDiagram
autonumber
participant IO as Adafruit IO
participant Device as WipperSnapper Device
participant Display as Display Controller
participant Driver as Display Driver

IO->>Device: B2D { Write }
Note over IO,Device: descriptor: {spi: {...}}<br/>message: "Hello World"

Device->>Display: Forward text content
Display->>Driver: Render text with text_size
Driver->>Display: Text rendered

Driver->>Display: Update complete
Note over Display: For EPD: Wait for busy pin<br/>For TFT: Immediate
```

### Remove a Display

```mermaid
sequenceDiagram
autonumber
participant IO as Adafruit IO
participant Device as WipperSnapper Device
participant Display as Display Controller
participant Driver as Display Driver

IO->>Device: B2D { Remove }
Note over IO,Device: descriptor: {spi: {...}}

Device->>Display: Deinitialize display
Display->>Driver: Cleanup and release resources
Driver->>Display: Resources freed

Display->>Device: Display removed
```

## Content Types for Write

`Write` carries its content in a `oneof content`, so more content types can be
added later. Today it has a single type:

```protobuf
message Write {
  InterfaceDescriptor descriptor = 1;  // Which display to write to
  oneof content {
    string message = 2;                // Monospace text message
  }
}
```

### Text Message

Monospace text rendered directly on the display:
```
message: "Temperature: 23.5C\nHumidity: 45%"
```
- Uses the display's default monospace font
- Sized according to `text_size` in `DisplayProperties`
- Line breaks with `\n`

For LED backpacks and character LCDs, the text is rendered according to the display type (e.g., numeric segments, character cells).

## E-Paper Display Considerations

### Update Speed

E-Paper displays have slower refresh rates than TFT displays:
- **Monochrome mode** - ~1-2 seconds per full refresh
- **Grayscale mode** - ~5-10 seconds per full refresh

### Busy Pin

The **pin_busy** signal indicates when the display is ready:
- HIGH - Display is busy updating
- LOW - Display is ready for next command

Always check busy pin before sending new content to EPD displays.

### Image Persistence

E-Paper displays retain their image without power, making them ideal for:
- Low-power applications
- Status displays that update infrequently
- Outdoor readability in direct sunlight

## Example Configurations

### Example 1: 5.83" E-Ink Display (UC8179)

```
B2D {
  add: {
    name: "weather-display",
    type: DISPLAY_CLASS_EPD,
    driver: "UC8179",
    panel: "5.83-648x480-mono",
    spi: {
      spi: {
        bus: 0,
        pin_cs: "D8"
      },
      pin_dc: "D10",
      pin_rst: "D9",
      pin_busy: "D11"
    },
    config_epd: {
      mode: EPD_MODE_MONO,
      properties: {
        width: 648,
        height: 480,
        text_size: 3
      }
    }
  }
}
```

### Example 2: TFT Display (ST7789) with PWM Backlight

```
B2D {
  add: {
    name: "status-screen",
    type: DISPLAY_CLASS_TFT,
    driver: "ST7789",
    spi: {
      spi: {
        bus: 0,
        pin_mosi: "D11",
        pin_sck: "D13",
        pin_cs: "D5"
      },
      pin_dc: "D6",
      pin_rst: "D9"
    },
    config_display: {
      width: 240,
      height: 135,
      rotation: 1,
      text_size: 2
    },
    backlight: {
      backlight_pwm: {
        pin: "D45",
        frequency: 1000,
        duty_cycle: 65535
      }
    }
  }
}
```

### Example 3: SSD1306 OLED over I2C

```
B2D {
  add: {
    name: "status-display",
    type: DISPLAY_CLASS_OLED,
    driver: "SSD1306",
    panel: "128x64",
    i2c: {
      device_address: 0x3C
    },
    config_display: {
      width: 128,
      height: 64,
      text_size: 1
    }
  }
}
```

### Example 4: 7-Segment LED Backpack over I2C

```
B2D {
  add: {
    name: "clock-display",
    type: DISPLAY_CLASS_LED_BACKPACK,
    driver: "HT16K33",
    panel: "4digit-7seg",
    i2c: {
      device_address: 0x70
    },
    config_led: {
      brightness: 8,
      alignment: LBA_RIGHT
    }
  }
}
```

### Example 5: Character LCD over I2C

```
B2D {
  add: {
    name: "info-display",
    type: DISPLAY_CLASS_CHAR_LCD,
    driver: "PCF8574",
    panel: "16x2",
    i2c: {
      device_address: 0x27
    },
    config_char_lcd: {
      rows: 2,
      columns: 16
    }
  }
}
```

### Example 6: Writing to a Display

```
B2D {
  write: {
    descriptor: {
      i2c: { ... }   // the same descriptor the display was added with
    },
    message: "12:34"
  }
}
```

### Example 7: Add with Initial Content

The `Add` message supports an optional `write` field for initial display content at check-in:

```
B2D {
  add: {
    name: "status-screen",
    type: DISPLAY_CLASS_TFT,
    driver: "ST7789",
    spi: { ... },
    config_display: { width: 240, height: 135 },
    write: {
      message: "Initializing..."
    }
  }
}
```

## Best Practices

### Display Naming

Use descriptive names that indicate the display's purpose:
- Good: `"weather-display"`, `"status-screen"`, `"sensor-dashboard"`
- Bad: `"display1"`, `"disp"`, `"d"`

### Panel Identifiers

For E-Paper displays especially, the same driver can support multiple panels:
- Format: `"{size}-{resolution}-{color_mode}"` or `"adafruit-{product_id}"`
- Examples: `"5.83-648x480-mono"`, `"4.2-300x400-gray"`, `"adafruit-6397"`

### Text Sizing

Choose text_size based on display resolution:
- **Small displays (<128px)**: text_size = 1
- **Medium displays (128-320px)**: text_size = 2
- **Large displays (>320px)**: text_size = 3+

### Update Frequency

- **E-Paper**: Limit updates to once per minute or less
- **TFT**: Can update as frequently as needed

## Related Documentation

- [spi.proto](spi.md) - Shared SPI bus and device pin configuration
- [i2c.proto](i2c.md) - For I2C-connected display device descriptors
- [pwm.proto](pwm.md) - For PWM backlight control
- [digital.proto](digital.md) - For digital backlight control
