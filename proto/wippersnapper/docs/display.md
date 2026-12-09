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
- **Parallel RGB (dot-clock)** - 16/18/24-bit parallel RGB panels (Qualia ESP32-S3, ESP32-S31 Korvo)
- **i8080** - 8- or 16-bit parallel Intel 8080 bus (T-Display-S3, Memento, external parallel TFTs)
- **DSI** - MIPI Display Serial Interface for high-resolution displays (e.g., ESP32-P4)
- **M6800 parallel** - HD44780 character LCDs wired directly (no I2C backpack)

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
| **HD44780** | Direct parallel connection (no backpack), uses the `m6800` descriptor |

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
the display by its `Descriptor` (the same descriptor sent in `Add.descriptor`),
which is unique per display on a device.

## Display Properties

Common display properties shared across graphical display types:

```protobuf
message DisplayProperties {
  int32 width     = 1;  // Display width in pixels
  int32 height    = 2;  // Display height in pixels
  int32 rotation  = 3;  // Clockwise 90° increments (0-3)
  int32 text_size = 4;  // Text scale factor (1 = 6x8px, 2 = 12x16px, ...)
  optional bool hide_status_bar = 5; // Status bar shows by default; true hides it
}
```

## Interface Configurations

All interfaces are arms of the `Descriptor` oneof, sent as `Add.descriptor` and repeated
in `Remove` / `Write` to identify the display:

```protobuf
message Descriptor {
  oneof descriptor {
    SpiDescriptor spi     = 1;
    ws.i2c.Descriptor i2c = 2;
    RgbDescriptor rgb     = 3;
    I8080Descriptor i8080 = 4;
    DsiDescriptor dsi     = 5;
    M6800Descriptor m6800 = 6;
  }
}
```

`rgb`, `i8080` and `dsi` reuse the tags that were commented out before `2.0.0-alpha.7`.
`rgb` and `i8080` changed shape, so older alpha firmware cannot decode them.

### SPI Display Configuration (`SpiDescriptor`)

SPI EPD and TFT displays share one message, `SpiDescriptor`. It wraps `ws.spi.Descriptor` from [spi.proto](spi.md) (SCK, MOSI, MISO, CS; the pins identify the bus) and adds the display-specific pins. Both EPD and TFT panels use the single `spi` arm of the `Descriptor` oneof; `Add.type` (`DC_EPD` / `DC_TFT`) selects the driver class.

* **spi** - `ws.spi.Descriptor` (SCK, MOSI, MISO, CS)
* **pin_dc** - Data/Command pin
* **pin_rst** - Reset pin (**optional**; leave empty when not wired, e.g. the eInk Feather Friend has no reset line and self-resets the driver at power-on). May be an IO-expander pin.
* **pin_sram_cs** - SRAM Chip Select pin (**optional**, EPD only, for buffering; leave empty for TFT). May be an IO-expander pin.
* **pin_busy** - Busy signal pin (**optional**, EPD only, indicates when display is ready; leave empty for TFT)

### I2C Configuration

I2C displays use `ws.i2c.Descriptor` (address space and device address). See [i2c.md](i2c.md) for details.

### Parallel data bus (`ParallelPinDescriptor`)

Every parallel interface carries its data lines in one shared message, embedded as `data_bus`:

```protobuf
message ParallelPinDescriptor {
  repeated string pins = 1; // Data pins, D0 first. Empty = board-defined.
}
```

* **Order** - least-significant line first: `pins[0]` is D0.
* **Width** - the number of entries is the bus width (i8080: 8 or 16; RGB: 16, 18 or 24; M6800: 8, or 4 for 4-bit mode).
* **Empty** - use the board definition's built-in panel pins (see below).
* **Native GPIOs only** - data lines and strobes must not be IO-expander pins. Only `pin_rst` may be an expander pin.
* **Limit** - nanopb `max_count` is 16 for now, which covers i8080-16 and RGB565. RGB666 (18) and RGB888 (24) need it raised.

### i8080 Configuration (`I8080Descriptor`)

Intel 8080-style parallel bus (T-Display-S3, Memento, ILI9341-class breakouts in 8-bit mode):

* **data_bus** - `ParallelPinDescriptor`, D0..D7 or D0..D15
* **pin_dc** - Data/command (register select)
* **pin_wr** - Write strobe
* **pin_rd** - Read strobe (**optional**; unset if not wired)
* **pin_cs** - Chip select (**optional**; unset if tied low)
* **pin_rst** - Reset (**optional**; unset if not wired). May be an IO-expander pin.

### Parallel RGB Configuration (`RgbDescriptor`)

Parallel RGB "dot-clock" panels (Qualia ESP32-S3, ESP32-S31 Korvo). Replaces the pre-release `TtlRgb666Descriptor`.

* **data_bus** - `ParallelPinDescriptor` with 16 (RGB565), 18 (RGB666) or 24 (RGB888) lines in bus order: all blue lines LSB first, then all green, then all red (the ESP-IDF `esp_lcd` `data_gpio_nums` order)
* **pin_de** - Data enable
* **pin_vsync** - Vertical sync
* **pin_hsync** - Horizontal sync
* **pin_pclk** - Pixel (dot) clock
* **pin_rst** - Panel reset (**optional**; unset if not wired). May be an IO-expander pin.

Porch and sync timings are not carried in the descriptor. Firmware selects them from `Add.panel`.

### M6800 Configuration (`M6800Descriptor`)

Motorola 6800-style parallel bus, as used by HD44780-compatible character LCDs wired
directly (no I2C backpack). `Add.driver` is `"HD44780"`; `config_char_lcd` sets rows and columns as for the I2C backpacks.

* **data_bus** - `ParallelPinDescriptor` with 8 lines (D0..D7), or 4 lines for 4-bit mode (the panel's D4..D7, ascending)
* **pin_rs** - Register select
* **pin_en** - Enable strobe
* **pin_rw** - Read/write (**optional**; unset if tied to ground, i.e. write-only)

### DSI Configuration (`DsiDescriptor`)

MIPI DSI displays use dedicated differential pads (not GPIOs) for clock and data lanes:

* **bus** - DSI host index (0 if only one DSI peripheral)
* **pin_rst** - Panel reset override (**optional**; unset to use the board default). May be an IO-expander pin.

### Board-defined vs descriptor-carried pins

Whether parallel pins come from the board or the message is decided by `data_bus.pins`
([#239](https://github.com/adafruit/Wippersnapper_Protobuf/issues/239)):

* **Empty `data_bus.pins`** (including a wholly empty arm, e.g. `i8080: {}` or `rgb: {}`):
  the display is the board's built-in panel and firmware takes every pin from the board
  definition. Any control pin that is explicitly set overrides the board value for that one signal.
* **Non-empty `data_bus.pins`**: the descriptor is authoritative. An unset optional pin means
  "not wired", never "board default". Firmware rejects a list whose length is not valid for the interface.
* **DSI**: lanes are dedicated pads, so the descriptor is `bus` only; `pin_rst` overrides the
  reset for panels whose reset is a GPIO.

An empty arm still encodes (as a zero-length submessage), so `Remove` and `Write` can match it.
A board has at most one built-in panel per interface, so the empty descriptor is unique on a device.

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

Used for TFT, OLED, RGB, i8080, and DSI displays:

* **width, height** - Display dimensions in pixels
* **rotation** - Display rotation (0-3)
* **text_size** - Text scale factor

## Backlights and Power Rails

Display messages do not configure backlights or panel power-enable rails.
Drive those pins as their own `digital` or `pwm` components.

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
Note over IO,Device: type: DC_EPD<br/>driver: "UC8179"<br/>panel: "5.83-648x480-mono"<br/>descriptor: {spi: {spi, pin_dc, pin_busy}}<br/>config_epd: {mode, properties}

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
  Descriptor descriptor = 1;  // Which display to write to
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
    type: DC_EPD,
    driver: "UC8179",
    panel: "5.83-648x480-mono",
    descriptor: {
      spi: {
        spi: {
          pin_sck: "SCK",
          pin_mosi: "MOSI",
          pin_cs: "D8"
        },
        pin_dc: "D10",
        pin_rst: "D9",
        pin_busy: "D11"
      }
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

### Example 2: TFT Display (ST7789)

```
B2D {
  add: {
    name: "status-screen",
    type: DC_TFT,
    driver: "ST7789",
    descriptor: {
      spi: {
        spi: {
          pin_mosi: "D11",
          pin_sck: "D13",
          pin_cs: "D5"
        },
        pin_dc: "D6",
        pin_rst: "D9"
      }
    },
    config_display: {
      width: 240,
      height: 135,
      rotation: 1,
      text_size: 2
    }
  }
}
```

### Example 3: SSD1306 OLED over I2C

```
B2D {
  add: {
    name: "status-display",
    type: DC_OLED,
    driver: "SSD1306",
    panel: "128x64",
    descriptor: {
      i2c: { address: 0x3C }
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
    type: DC_LED_BACKPACK,
    driver: "HT16K33",
    panel: "4digit-7seg",
    descriptor: {
      i2c: { address: 0x70 }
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
    type: DC_CHAR_LCD,
    driver: "PCF8574",
    panel: "16x2",
    descriptor: {
      i2c: { address: 0x27 }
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
    type: DC_TFT,
    driver: "ST7789",
    descriptor: { spi: { ... } },
    config_display: { width: 240, height: 135 },
    write: {
      message: "Initializing..."
    }
  }
}
```

### Example 8: T-Display-S3 (i8080, full pin list)

```
B2D {
  add: {
    name: "t-display",
    type: DC_TFT,
    driver: "ST7789",
    descriptor: {
      i8080: {
        data_bus: { pins: ["D39", "D40", "D41", "D42", "D45", "D46", "D47", "D48"] },
        pin_dc: "D7",
        pin_wr: "D8",
        pin_rd: "D9",
        pin_cs: "D6",
        pin_rst: "D5"
      }
    },
    config_display: { width: 320, height: 170, rotation: 1 }
  }
}
```

### Example 9: Qualia ESP32-S3 (RGB, board-defined pins)

```
B2D {
  add: {
    name: "qualia-panel",
    type: DC_TFT,
    driver: "ST7701S",
    panel: "TL021WVC02",   // selects the dot-clock timings in firmware
    descriptor: {
      rgb: {}   // empty arm: all pins from the board definition
    },
    config_display: { width: 480, height: 480 }
  }
}
```

### Example 10: MIPI DSI panel

```
B2D {
  add: {
    name: "p4-panel",
    type: DC_TFT,
    driver: "EK79007",
    descriptor: {
      dsi: { bus: 0 }
    },
    config_display: { width: 1024, height: 600 }
  }
}
```

### Example 11: 16x2 HD44780 character LCD (M6800, 4-bit mode)

```
B2D {
  add: {
    name: "lcd-16x2",
    type: DC_CHAR_LCD,
    driver: "HD44780",
    descriptor: {
      m6800: {
        data_bus: { pins: ["D5", "D4", "D3", "D2"] },   // panel D4..D7
        pin_rs: "D7",
        pin_en: "D6"
      }
    },
    config_char_lcd: { rows: 2, columns: 16 }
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
