# BP_PowerSupply

> This is a work in progress and not yet fully implemented.

Supply [BP_Light](BP_Light) components with power.

## Features
### Power Supply Settings

| Property | Type                            | Default Value | Description                                                                                                                              |
| --- |---------------------------------|---------------|------------------------------------------------------------------------------------------------------------------------------------------|
| Is Active? | `Boolean`                       | True          | If true, the power supply is active.                                                                                                     |
| Provided Voltage | `Float`                         | 0.0         | Voltage provided by the power supply.                                                                                                    |
| Connected Lights | `Array<`[BP_Light](BP_Light)`>` | []            | Array of lights directly connected to the power supply. The power distribution is beeing handled inside `BP_Light` -> `Connected Lights` |