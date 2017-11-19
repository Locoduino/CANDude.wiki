CANDude is an Arduino library for the popular Microchip MCP2515 CAN controller.

# Configuration: The `CANDudeSettings` class

This section describes how the configuration of the controller is done. Of course the best configuration is automaticaly computed and you do not have to know every detail to use CANDude. The information you have to provide compute a configuration are:

- The frequency of the crystal used on the MCP2515. Usually it is 8MHz or 16MHz. However if you do your own hardware, you can go up to 40MHz when using a 5V power supply of 25MHz if you use a 3.3V power supply. Internally, the MCP2515 uses a clock that have a frequency equal to the crytal frequency divided by 2.
- The wished baud rate for you bus. All baud rates are not feasable.

The configuration of a CAN controller consists in defining a set of values. The duration of a bit transmission is cut in 5 to 25 Time Quanta (TQ) so that the baud rate is the clock of the MCP2515 divided by the number of TQs in a bit. The TQs in a bit are divided in four segments: the **Synchronization Segment**, the **Propagation Segment**, the **Phase Segment 1** and the **Phase Segment 2**. the **Synchronization Segment** is hardwired to 1 and cannot be set.
So we have:

- The **Baud Rate Prescaler** or **BRP** value. This is clock ratio between the clock of the MCP2515 (ie the crystal frequency divided by 2) and the TQ clock.
- The **Propagation Segment**, or **PS**, that represents the physical propagation time on the bus.
- The **Phase Segment 1**, **PS1**, and **Phase Segment 2**, **PS2**, are used to compensate the syncronization errors between nodes on the bus. If the node is in advance, **PS1** is lenghtened. If the node is late, **PS2** is shortened. The **Synchronization jump width** or **SJW** sets the maximum number of TQ used to lengthen or shorten the segments. The bit on the bus is sampled between **PS1** and **PS2** in case of single sampling or 3 times, 1 TQ before the end of **PS1**, 1/2 TQ before the end of **PS1** and at the end of **PS1**.

## The constructor

`CANDudeSettings::CANDudeSettings` does the compuation of the configuration and takes 3 arguments.

The first one, an `uint32_t`, is the MCP2515 crystal frequency in hertz. Conveniently 2 values corresponding to popular configurations are provided: `mcp2515::CRYSTAL_16MHZ`and `mcp2515::CRYSTAL_8MHZ` but any value in the interval 1 000 000 to 40 000 000 can be used.

The second one, an `uint32_t`, is the wished baud rate expressed in bits per second. Any value can be used up to 1 000 000 (1 Mb/s).

Optionally, a third `uint32_t` argument can be provided: the maximum baudrate error in parts per million. When computing the best configuration for a wished baudrate, the actual baudrate can be different. By default baudrate error is set to 600 but you can provide your own.

The maximum time to compute a configuration on a 16MHz Arduino Uno is 5,052 ms. Tested with wished baudrates ranging from 1 to 1 000 000.

## `wishedBaudRate()`

`wishedBaudRate()` returns the wished baudrate of the configuration, an `uint32_t`.

## `CANCrystal()`

`CANCrystal()` returns the crystal frequency of the configuration, an `uint32_t`.

## `configOk()`

`configOk()` returns a `bool` which is `true` if the computed configuration is feasible and `false` otherwise. The best computed configuration is unfeasible if:

- The crystal frequency is out of range. In this case none of the function below does return a significant value.
- The wished baudrate is greater than 1 000 000.  In this case none of the function below does return a significant value.
- The baud rate error is greater than the max error.

## `brp()`

`brp()` returns an `uint8_t` ranging from 0 to 63, the baud rate prescaler value minus 1.

## `ps()`

`ps()` returns an `uint8_t`, ranging from 0 to 7, the number of TQ minus 1 in the **propagation segment**.

## `ps1()`

`ps1()` returns an `uint8_t`, ranging from 0 to 7, the number of TQ minus 1 in the **phase segment 1**.

## `ps2()`

`ps1()` returns an `uint8_t`, ranging from 1 to 7, the number of TQ minus 1 in the **phase segment 2**.

## `sjw()`

`sjw()` returns  an `uint8_t`, ranging from 0 to 3, the maximum number of TQ for resynchronization.

## `tripleSampling()`

`tripleSampling()` returns a `bool` which is `true` if the computed configuration has selected a triple sampling and `false` otherwise.

## `actualBaudRate()`

`actualBaudRate()` returns an `uint32_t`, the actual baudrate of the bus.

## `absoluteError()`

`absoluteError()` returns an `int32_t`, the absolute error between the wished baudrate and the actual baudrate. Of course it can be negative.

## `samplePoint()`

`samplePoint()` returns an `uint16_t` which is the sample point in per thousand of the bit time. For instance a value of 666 means the sample point is at 66,6% of the bit time. Configuration computation keeps the sample point between 60% and 70% of the bit time as recommanded in the datasheet (see §5.5, page 43). However some configurations may have a sample point at up to 71,4%.

## `PPMError()`

`PPMError()` returns an `uint32_t` which is the relative error in parts per million between the wished baudrate and the actual baudrate.

## `timeQuantaCount()`

`timeQuantaCount()` returns an `uint8_t` which is the number of TQ in a bit.

## `print()`

`print()` prints on `Serial` a summary of the configuration. For instance, with a wished baudrate of 500k and a 16MHz crystal we get:

```
+-+-----+-----+-----+
| |     |     |     | Baud=500000 BRP=1 TQCount=16 SamplePoint=687 error=0 PPM=0
+-+-----+-----+-----+
```

At left we get the time of the Sync Seg (1), the **PS**, 5, the **PS1**, 5 and the **PS2**, 5.