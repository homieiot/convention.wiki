# Types

### temperature

PUB `temperature/temperature` (e.g. `22.6`)

PUB `temperature/unit` (e.g. `C`)

### shutters

PUB `shutters/level` (percentage, e.g. `50`)

SUB `shutters/level/set` (percentage, e.g. `100`)

### radiator

PUB `radiator/mode` (one of `comfort`, `eco`, `anti-freeze`, `off`)

SUB `radiator/mode/set` (one of `comfort`, `eco`, `anti-freeze`, `off`)

### switch

PUB `switch/state` (one of `on`, `off`)

PUB `switch/state/set` (one of `on`, `off`)

**Aliases**: `light`