<!-- Annex32 manuale 2.99.29, sezione "RMT Module" (testo verbatim, immagini omesse) -->

RMT Module

The Remote Control Peripheral (RMT) module on the ESP32 is a versatile and powerful feature designed to handle protocols that require precise timing, such as infrared remote control transmissions,
LED strip control, and other time-sensitive communication protocols. Unlike typical digital I/O operations, the RMT module can generate and decode signals with highly accurate timing, allowing it to handle
various transmission standards with minimal CPU involvement.

Key Features
   -    Precise timing control for generating and receiving signals
   -    Flexible channel configuration
   -    Support for continuous transmission using circular buffer mode
   -    Carrier modulation and demodulation capabilities

The number of RMT channels, their configuration for transmission (TX) and reception (RX), and the available buffer sizes depend on the specific ESP32 chip variant:

ESP32    Total RMT    Buffer    Total    Memory Management    Channel    RX
Variant    Channels    Size per    RMT    Sync    demodulation
Channel    RAM    Capability    Capability

ESP32    8    64 x 32-bit   512 x    Each channel can use up to 64    NO    NO
memory    32-bit   memory items (1 block).
items    Channels can share memory
blocks if required. Memory
blocks are dynamically
allocated to channels.

ESP32-    4    48 x 32-bit   192 x    Each channel can use up to 48    YES    YES
  S2    memory    32-bit   memory items (1 block).
items    Memory is dynamically
allocated, and multiple blocks
can be assigned to a single
channel.

ESP32-    8    48 x 32-bit   384 x    Channels 0-3 are TX only, and    YES    YES
  S3    memory    32-bit   Channels 4-7 are RX only.
items    Each channel can use up to 48
4 TX    memory items (1 block).
             Channels    Memory allocation is dynamic,
(0-3)    and blocks can be shared
among channels to optimise
4 RX    usage.
             Channels

              (4-7)

ESP32-    4    48 x 32-bit   192 x     Channels 0-1 are TX only, and   YES    YES
  C3    memory    32-bit    Channels 2-3 are RX only.
items    Each channel can use up to 48
              2 TX    memory items (1 block).
            Channels    Memory allocation is dynamic,
              (0-1)    and blocks can be shared
among channels to optimise
              2 RX    usage.
            Channels
              (2-3)

Memory Management and Synchronisation of RMT Channels

The RMT module on each ESP32 chip variant uses a flexible memory management system that allows memory blocks to be dynamically assigned to individual channels based on the application's needs:

   1. Memory Blocks: Each channel is assigned a specific number of memory items, which store 32-bit wide data per item. Depending on the variant, each channel can use up to a maximum number of
      48 or 64 items (a block). By default each channel is associated with a single block.
   2. Dynamic Allocation: The allocation of memory blocks to channels is dynamic, allowing a channel to be configured to use multiple memory blocks based on the protocol requirements. For example, a
      channel may need more memory blocks to handle longer data sequences or more complex communication protocols.
   3. Channel Synchronisation: Some ESP32 variants support the synchronisation between different RMT channels. This feature enables precise coordination of signal generation across multiple
      channels, which is especially useful for controlling multiple devices simultaneously or handling complex communication protocols that require synchronised timing.

Clock Divider

The RMT module operates with a clock divider that scales the main system clock down to a lower frequency suitable for precise timing operations. The default clock source for the RMT module is derived
from the system clock running at 80 MHz. The clock divider adjusts this frequency to meet the specific timing requirements of the application.

   - The clock divider value determines how many system clock cycles are used to produce one RMT clock cycle. The divider starts at 80, meaning the RMT clock is derived by dividing the 80 MHz
     system clock by the divider value. This scaling allows for various timing configurations, enabling the RMT module to handle different pulse widths and frequencies.

For example, with a clock divider of 80, the RMT clock frequency is    providing a time resolution of 1 microsecond per tick. Adjusting the divider allows for finer control over timing and
signal generation.

RMT RAM Composition

The RMT module utilises dedicated RAM to store and process signal data.

Each entry in the RMT RAM is a 32-bit word divided into four fields, structured as follows:

    Field    Description    Bits

    level0    Level of the first pulse (high/low)    1 bit

  duration0    Duration of the first pulse in ticks    15 bits

    level1    Level of the second pulse (high/low)    1 bit

  duration1    Duration of the second pulse in ticks    15 bits

Each memory item consists of these four fields, totaling 32 bits (4 bytes) per item. This structure allows the RMT module to precisely control pulse lengths and signal states, enabling accurate signal
generation and decoding. Each RMT item represents a single pulse, with the following fields:

   -   Level0: The state of the signal for the first half of the pulse.
   -   Duration0: The length of time the signal remains at Level0. The value is set in ticks, where each tick is determined by the clock divider.
   -   Level1: The state of the signal for the second half of the pulse.
   -   Duration1: The length of time the signal remains at Level1. Similar to Duration0, this is set in ticks.

The number of items used depends on the number of pulses that need to be sent or received. Each channel can store multiple items, up to the limit specified in the table above.

The minimum value for the duration is zero (0) and is interpreted as a transmission end-marker.

The ‘duration’ fields represent the length of the pulse in terms of clock ticks. By specifying the duration, you determine how long the signal should be held at a particular level before transitioning to the next
state. This allows for the precise timing and modulation of signals, crucial for tasks such as generating complex waveforms or encoding data.

For example, using a clock divider of 80, each tick corresponds to 1 microsecond.

Therefore, the Duration0 and Duration1 fields directly represent pulse lengths in microseconds.

Memory Block Extension
   - All ESP32 variants allow for extending the memory blocks allocated to certain RMT channels by reducing the total number of available channels. This feature enables users to configure longer, more
     complex signal patterns by increasing the buffer size for specific channels. For example, on the ESP32, you can configure:
          - 8 channels with 64 items each (one block each)
          - 4 channels with 128 items each (two block each)
          - 2 channels with 256 items each (four block each)
   - This flexibility allows users to balance between the number of channels and the complexity of signals they can generate or receive. By reallocating memory, it is possible to tailor the RMT peripheral
     to meet the specific needs of the application, whether it involves fewer channels with longer signal patterns or more channels with shorter patterns.

RMT Transmit Synchronisation
Transmit synchronisation in the context of RMT (Remote Control Transceiver) refers to the ability to start multiple transmit channels simultaneously with precise timing. This feature is crucial for applications
that require coordinated output across multiple channels, such as:
   - Controlling complex LED matrices or strips
   - Generating multi-channel waveforms
   - Implementing protocols that require precise timing across multiple signal lines
   The goal of transmit synchronisation is to ensure that multiple RMT channels begin their transmission at exactly the same moment, eliminating any timing discrepancies between channels.
   Different ESP32 variants have varying levels of support for transmit synchronisation:
           1. ESP32:
              This earlier variant does not have built-in hardware support for TX synchronisation.
           2. ESP32-S2, ESP32-S3 and ESP32-C3:
              These newer variants include hardware support for TX synchronisation. They feature a synchronisation manager that can coordinate the start of transmission across multiple TX channels with
              high precision. This hardware-based approach allows for more accurate and reliable synchronised transmissions.

TX Transmitter Mode

In the transmitter mode, the RMT module of the ESP32 provides versatile capabilities for transmitting data. Key features include:

   - Idle Level (idle_level): Set the signal level (high or low) on the RMT output when it is idle. This ensures a consistent signal state between transmissions.
   - Loop Enable (loop_en): Enable or disable continuous looping of the data transmission.
   - Carrier Signal: The RMT module supports the use of a carrier signal to modulate the output. This carrier signal can be customised with the following parameters:
            - Enable Carrier Signal (carrier_en): Activate the carrier signal to modulate the output as required.
            - Carrier Frequency (carrier_freq_hz): Set a specific frequency (e.g., 38 kHz), which is commonly used in IR communication.
            - Duty Cycle Percentage (carrier_duty_percent): Adjust the duty cycle of the carrier signal to define the proportion of time the signal is high within each period. This can be set to values such
             as 33% or any other percentage based on application needs.
            - Carrier Level (carrier_level): Specify the level (high or low) of the RMT output when the carrier is active, determining whether the carrier signal starts with a high or low output.

RX Reception Mode

In the reception mode, the RMT module provides several configurable parameters to optimise signal reception and processing:

   - Enable Filter (filter_en): Activates a filter on the input of the RMT receiver to remove noise and unwanted signals.
   - Filter Threshold (filter_ticks_thresh): Sets the threshold for the filter in terms of the number of ticks. Pulses shorter than this value will be filtered out. The acceptable range for this value is from 0 to
      255 ticks.
   - Idle Threshold (idle_threshold): Defines a pulse length threshold in ticks that will cause the RMT receiver to enter an idle state. Pulses longer than this threshold will be ignored, helping to manage
      longer, non-relevant signals.

Additionally, the RMT module can optionally demodulate the input signal using the following parameters:

   - Enable Carrier Demodulation (rm_carrier): Activates the carrier demodulation feature to process modulated signals.
   - Carrier Frequency (carrier_freq_hz): Specifies the frequency of the carrier signal in Hz, used for demodulation. This allows the receiver to correctly interpret signals modulated at specific
     frequencies.
   - Carrier Duty Cycle (carrier_duty_percent): Sets the duty cycle of the carrier signal in percentage, which helps in accurately decoding the modulated signal.
   - Carrier Level (carrier_level): Defines the level of the RMT input where the carrier is modulated, indicating whether the carrier signal affects the input when active.

RX Reception Event

The RMT uses the OnInfrared event for the reception of RX data. This event is triggered immediately when the RMT module receives incoming data.

RMT Command Functions

       RMT.SETUP_TX channel, pin [, clk_div] [, mem_block_num] [, idle_level] [, loop_en] [, carrier_en] [, carrier_freq_hz] [, carrier_duty_percent] [,
       carrier_level]

             - Purpose: Configures an RMT channel for transmission.
             - Arguments:
■ channel: RMT channel number (integer)
■ pin: GPIO pin number (integer)
■ clk_div: Clock divider (optional integer, default is 80)
■ mem_block_num: Number of memory blocks (optional integer, default is 1)
■ idle_level: Idle level for the channel (optional integer, default is RMT_IDLE_LEVEL_LOW)
■ loop_en: Enable looping (optional boolean, default is false (0))
■ carrier_en: Enable carrier signal (optional boolean, default is false (0))
■ carrier_freq_hz: Carrier frequency in Hz (optional integer, default is 38000)
■ carrier_duty_percent: Carrier duty cycle percentage (optional integer, default is 33)
■ carrier_level: Carrier level (optional integer, default is RMT_CARRIER_LEVEL_HIGH)
             - Description: Sets up the RMT channel for transmission with specified parameters. Uninstalls and reconfigures the RMT driver.

       RMT.WRITE channel, num_items, name [, wait]

             - Purpose: Sends data items on an RMT channel.
             - Arguments:
■ channel: RMT channel number (integer)
■ num_items: Number of items to write (integer)
■ name: Integer array containing the data items, where each element is a 32-bit word that encodes levels and periods.
■ wait: Wait for transmission to complete (optional boolean, default is true)
             - Description: Writes an array of RMT items to the specified channel. The name parameter represents an integer array where each element is a 32-bit word combining both the levels (1-bit) and
             periods (15-bits each for high and low durations) required for transmission. Optionally waits for the transmission to complete.

       RMT.ENCODE channel, num_items, array() [, wait]

             - Purpose: Encodes data items for transmission on an RMT channel.
             - Arguments:
■ channel: RMT channel number (integer)
■ num_items: Number of items to encode (integer)
■ array: A two-dimensional array containing the data to encode:
■ array[x][0]: Level 0
■ array[x][1]: Duration 0
■ array[x][2]: Level 1
■ array[x][3]: Duration 1
■ wait: Wait for transmission to complete (optional boolean, default is true)
             - Description: Encodes data for transmission from a two-dimensional array where each row represents a data item to be transmitted. The array must be defined beforehand with levels and
             durations structured as shown. The encoded data is then written to the specified channel, and it optionally waits for transmission to complete.

       RMT.SETUP_RX channel, pin [, clk_div] [, mem_block_num] [, invert] [, filter_en] [, filter_ticks_thresh] [, idle_threshold] [, rm_carrier] [,
       carrier_freq_hz] [, carrier_duty_percent] [, carrier_level]

            - Purpose: Configures an RMT channel for reception.
            - Arguments:
■ channel: RMT channel number (integer)
■ pin: GPIO pin number (integer)
■ clk_div: Clock divider (optional integer, default is 80)
■ mem_block_num: Number of memory blocks (optional integer, default is 1)
■ invert: Inverts the polarity of the signal (optional integer, default is false (0))
■ filter_en: Enable filter (optional boolean, default is true (1))
■ filter_ticks_thresh: Filter ticks threshold (optional integer, default is 100)
■ idle_threshold: Idle threshold (optional integer, default is 65535)
■ rm_carrier: Remove carrier signal (optional boolean, default is true)
■ carrier_freq_hz: Carrier frequency in Hz (optional integer, default is 38000)
■ carrier_duty_percent: Carrier duty cycle percentage (optional integer, default is 33)
■ carrier_level: Carrier level (optional integer, default is RMT_CARRIER_LEVEL_HIGH)
            - Description: Configures the RMT channel for reception with specified parameters. Uninstalls and reconfigures the RMT driver, sets up a ring buffer for received data, and starts the reception.

       RMT.READ array()

            - Purpose: Reads data items from an RMT channel.
            - Arguments:
■ array: Integer array where the received data will be stored, with each element being a 32-bit word that encodes levels and periods.
            - Description: Reads data from the RMT ring buffer and stores it in an integer array (array). The array will contain 32-bit words, with each word representing the levels (1-bit) and periods (15-
            bits each for high and low durations) that were received. The array must be pre-defined before use.

       RMT.DECODE array()

            - Purpose: Decodes received data from an RMT channel.
            - Arguments:
■ array: A two-dimensional array to store the decoded data:
■ array[x][0]: Level 0
■ array[x][1]: Duration 0
■ array[x][2]: Level 1
■ array[x][3]: Duration 1
            - Description: Decodes data from the RMT ring buffer into a two-dimensional array format where each row corresponds to a decoded item with levels and durations structured as shown. The
            array must be pre-defined before use.

       RMT.ADD_GROUP channel

            - Purpose: Adds an RMT channel to a group for synchronised transmission.
            - Arguments:
■ channel: RMT channel number (integer)
            - Description: Adds the specified RMT channel to a group. This is used to define a set of channels that should transmit signals simultaneously. The transmission is synchronised, starting only
            when all channels in the group are ready.

       RMT.DEL_GROUP channel

            - Purpose: Removes an RMT channel from a group.
            - Arguments:
■ channel: RMT channel number (integer)
            - Description: Removes the specified RMT channel from a group. This action stops the channel from being part of a synchronised transmission group.

       RMT.END channel

            - Purpose: Terminates (unistall) an RMT channel.
            - Arguments:
■ channel: RMT channel number (integer)
            - Description: Uninstall the specified RMT channel. This action stops the channel from being active and frees the corresponding GPIO pin.

Synchronisation in Groups

The RMT.ADD_GROUP and RMT.DEL_GROUP commands manage the synchronisation of multiple RMT channels for transmission. By adding channels to a group, the user specifies which channels should
start transmitting at the same time. The transmission begins only when all channels in the group are ready, ensuring synchronised signal output across multiple channels. When a writing command is given
on the last channel of the group, the synchronised transmission can commence, providing coordinated timing for applications that require multiple simultaneous signals.

Example 1: RMT Transmission of a Pulse Sequence
This example demonstrates how to use the RMT (Remote Control) module on an ESP32 to transmit a sequence of pulses using the RMT.ENCODE command. Let's break down the example to understand
what each part does and how it works.

' RMT example: set a sequence of 3 pulses of 1ms, 2ms, 3ms with 20msec between
dim a(10,5)
a(0,0) = 1 : a(0,1) = 1000: a(0,2) = 0 : a(0,3) = 20000
a(1,0) = 1 : a(1,1) = 2000: a(1,2) = 0 : a(1,3) = 20000
a(2,0) = 1 : a(2,1) = 3000: a(2,2) = 0 : a(2,3) = 20000
a(3,0) = 0 : a(3,1) = 0   : a(3,2) = 0 : a(3,3) = 0

' channel, pin, clk_div, num_blocks, idle_level, loop_en, carrier_en,
carrier_freq, carrier_duty_percent, carrier_level
RMT.Setup_TX 0, 47, 80, 1, 0, 1, 1, 38000, 33, 1
RMT.ENCODE 0, 3, a()
end

Pulse Sequence Setup

The sequence of pulses is defined using a 2-dimensional array named a in the example, where each row represents one RMT item containing pulse levels and durations.

dim a(10,5)
a(0,0) = 1 : a(0,1) = 1000: a(0,2) = 0 : a(0,3) = 20000
a(1,0) = 1 : a(1,1) = 2000: a(1,2) = 0 : a(1,3) = 20000
a(2,0) = 1 : a(2,1) = 3000: a(2,2) = 0 : a(2,3) = 20000
a(3,0) = 0 : a(3,1) = 0   : a(3,2) = 0 : a(3,3) = 0

   - a(n, m): Represents a 2-dimensional array where:
            - a(0,0) to a(3,3) define the pulse sequence.
            - Column Definitions:
■ a(x,0): Level0 - The logic level of the pulse for the first phase.

■ a(x,1): Duration0 - Duration (in ticks) for Level0.
■ a(x,2): Level1 - The logic level of the pulse for the second phase.
■ a(x,3): Duration1 - Duration (in ticks) for Level1.

Explanation of the Sequence

   - a(0,0) to a(0,3): First pulse:
            - Level0 = 1 (High)
            - Duration0 = 1000 ticks (1ms)
            - Level1 = 0 (Low)
            - Duration1 = 20000 ticks (20ms gap)
   - a(1,0) to a(1,3): Second pulse:
            - Level0 = 1 (High)
            - Duration0 = 2000 ticks (2ms)
            - Level1 = 0 (Low)
            - Duration1 = 20000 ticks (20ms gap)
   - a(2,0) to a(2,3): Third pulse:
            - Level0 = 1 (High)
            - Duration0 = 3000 ticks (3ms)
            - Level1 = 0 (Low)
            - Duration1 = 20000 ticks (20ms gap)
   - a(3,0) to a(3,3): Terminates the sequence:
            - All fields set to 0, indicating the end of transmission.

RMT Setup for Transmission

RMT.Setup_TX 0, 47, 80, 1, 0, 1, 1, 38000, 33, 1

The RMT.Setup_TX command configures the transmitter with specific parameters:

   -   0: Channel number (0).
   -   47: GPIO pin number (47).
   -   80: Clock divider, resulting in a 1 MHz RMT clock.
   -   1: Number of memory blocks.
   -   0: Idle level set to low.
   -   1: Loop enable, which allows the transmission to repeat indefinitely.
   -   1: Carrier signal enabled.
   -   38000: Carrier frequency in Hz (38 kHz).
   -   33: Carrier duty cycle (33%).
   -   1: Carrier level set to high when the carrier is active.

Encoding and Transmitting the Pulse Sequence

RMT.ENCODE 0, 3, a()

The RMT.ENCODE command encodes the pulse sequence for transmission with the following parameters:

   - 0: Channel number.
   - 3: Number of items to encode (3 pulses).
   - a(): The name of the array containing the pulse sequence.

Explanation of the Functionality

This example sets up the RMT module to send a series of three pulses, each with increasing duration, followed by a 20 ms gap. The RMT transmitter is configured to loop this sequence indefinitely.

By using the RMT.ENCODE command, the user specifies the pulse sequence data, which the ESP32 will transmit on GPIO pin 47. The transmission repeats in a loop until explicitly stopped.

Key Points

   - Customizable Pulse Sequences: The example shows how to define complex sequences of pulses with varying durations and levels.
   - Loop Transmission: By setting the loop enable parameter to 1, the transmission repeats indefinitely, which is useful for applications that require a constant signal output.
   - Carrier and Idle Control: The carrier is enabled with a frequency of 38 kHz and a 33% duty cycle, suitable for applications like IR communication.

Example 2: RMT Transmission of a Sinusoidal Pattern

This example configures the ESP32's RMT module to transmit a sinusoidal signal pattern using 256 data items. The waveform is generated using the sin() function to create a sequence of pulses that
simulate a sine wave, which is useful for applications like signal generation, testing, or remote control emulation.

' RMT demo for generating a sinusoidal signal pattern using 256 data items
dim s(256, 4)
for z = 0 to 256
  s(z,0) = 1
  s(z,1) = sin(z/256*PI*2) * 500 + 501
  s(z,2) = 0
  s(z,3) = 5000
next z
' channel, pin, clk_div, num_blocks, idle_level, loop_en, carrier_en,
carrier_freq, carrier_duty_percent, carrier_level
RMT.Setup_TX 0, 47, 80, 6, 0, 1
rmt.ENCODE 0, 256, s(), 0
end

Explanation of the Example

   1. Define the Data Array:
            - A 2-dimensional array s(256, 4) is defined to store 256 items, where each item represents a part of the sinusoidal waveform.
            - Each item contains four fields:
■ s(z,0): Level of the RMT output (1 or 0).
■ s(z,1): Duration of the high or low level in clock ticks (calculated using a sine function).
■ s(z,2): Level of the RMT output after the initial duration (0 in this case).
■ s(z,3): Duration of the low level after the initial pulse (fixed at 5000 ticks).
   2. Populate the Array with Sinusoidal Data:
            - The for loop iterates from 0 to 256 to generate a sinusoidal pattern.
            - The duration s(z,1) is calculated using the sin() function to create a value that oscillates between 1 and 1001, simulating a sine wave. This is done by multiplying the sine function's result by 500
              and adding 501 to ensure a minimum duration.
   3. RMT Setup for Transmission:
            - RMT.Setup_TX initialises the RMT transmitter on channel 0, using GPIO pin 47, a clock divider (clk_div) of 80, and allocates 6 memory blocks (num_blocks = 6).
            - Idle_level is set to 0
            - Loop mode (loop_en) is enabled to continuously transmit the configured data.

   4. Encode and Transmit the Data:
            - rmt.ENCODE encodes the data array s() with 256 items and sends it on channel 0.
            - The function prepares the RMT module to transmit the sinusoidal pattern.

Memory Block Usage

The example uses 6 memory blocks to store at least 256 items:

   - Memory Block Capacity: Each block can store either 64 items or 48 items, depending on the ESP32 variant.
          - With 64 items per block, the 6 blocks can store a total of 384 items (6 × 64).
          - With 48 items per block, the 6 blocks can accommodate 288 items (6 × 48).

This ensures that the RMT module has enough capacity to handle the entire sequence of 256 items required for the sinusoidal pattern transmission.

Key Features of This Example

   - Continuous Sinusoidal Waveform Generation: The example demonstrates how to use the RMT module to generate a continuous sinusoidal waveform.
   - Flexible Configuration: The setup uses 6 memory blocks to ensure sufficient storage for the waveform, regardless of whether the block size is 64 or 48 items.

Example 3: Synchronized RMT Transmission of Sinusoidal Patterns

This example demonstrates how to use the ESP32's RMT module to transmit synchronised sinusoidal signal patterns using two different channels (0 and 2). Both channels are set up to transmit the same
sinusoidal waveform, but the transmissions are synchronised to start simultaneously. This is useful in applications where multiple signals must be generated in sync, such as in lighting systems.

' RMT demo for generating a sinusoidal signal pattern using 256 data items
K = 95 ' 95 points
dim s(K, 4)
for z = 0 to K
  s(z,0) = 1
  s(z,1) = sin(z/K*PI*2 - PI/2) * 500 + 501
  s(z,2) = 0
  s(z,3) = 5000
next z

' channel, pin, clk_div, num_blocks, idle_level, loop_en, carrier_en,
carrier_freq, carrier_duty_percent, carrier_level
RMT.Setup_TX 0, 47, 80, 2, 0, 1
RMT.Setup_TX 2, 21, 80, 2, 0, 1
rmt.add_group 0
rmt.add_group 2

rmt.ENCODE 0, K-1, s(), 0
pause 500
rmt.ENCODE 2, K-1, s(), 0
end

Explanation of the Example

   1. Define the Data Array:
            - The array s(K, 4) is defined to store K items (where K = 95), representing a sinusoidal waveform.
            - Each item in the array has four fields:
■ s(z,0): Level of the RMT output (1 or 0).
■ s(z,1): Duration of the high or low level in clock ticks, calculated using the sin() function to generate a sinusoidal pattern.
■ s(z,2): Level of the RMT output after the initial duration (0 in this case).
■ s(z,3): Duration of the low level after the initial pulse (fixed at 5000 ticks).
   2. Populate the Array with Sinusoidal Data:
            - The for loop iterates from 0 to K to generate the sinusoidal pattern.
            - The duration s(z,1) is calculated using sin(z/K*PI*2 - PI/2) * 500 + 501, which creates a shifted sine wave oscillating between 1 and 1001.
   3. Setup for RMT Transmission:
            - First Channel Setup (Channel 0):
■ RMT.Setup_TX initialises the RMT transmitter on channel 0, using GPIO pin 47, a clock divider (clk_div) of 80, and allocates 2 memory blocks (num_blocks = 2).
■ Loop mode (loop_en) is enabled to continuously transmit the configured data.
            - Second Channel Setup (Channel 2):
■ Similarly, RMT.Setup_TX initialises another RMT transmitter on channel 2, using GPIO pin 21, the same clock divider (clk_div) of 80, and 2 memory blocks.
■ Loop mode (loop_en) is also enabled for this channel.
   4. Add Channels to the Group for Synchronized Transmission:
            - rmt.add_group adds both channels (0 and 2) to a synchronisation group. This allows the signals from both channels to be transmitted simultaneously.
            - The transmission for both channels will start only when all channels in the group are ready.
   5. Encode and Transmit the Data:
            - rmt.ENCODE 0, K, s(), 0 encodes the data array s() with K items and sends it on channel 0.
            - After a pause of 500 milliseconds, rmt.ENCODE 2, K, s(), 0 encodes the data array s() with the same K items and sends it on channel 2.
            - The transmission will start simultaneously on both channels

Memory Block Usage

   - Each channel is configured to use 2 memory blocks.
          - Each memory block can store 64 or 48 items, depending on the configuration.
          - With 2 memory blocks, each channel can store a maximum of:
■ 128 items (2 × 64) if the block size is 64 items.
■ 96 items (2 × 48) if the block size is 48 items.
          - This configuration is sufficient to store the 95 items generated for the sinusoidal pattern.

Key Features of This Example

   - Synchronised Sinusoidal Waveform Transmission: This example demonstrates how to use two RMT channels to transmit synchronised waveforms, which is useful in applications requiring
     precise timing across multiple outputs.
   - Configurable Waveform: The sinusoidal pattern is generated dynamically using the sin() function, and its duration can be easily adjusted by modifying the parameters.
   - Flexible Grouping: Adding channels to a group (rmt.add_group) enables simultaneous transmission, which is critical in applications like synchronised lighting

Example 4: Infrared Signal Reception and Decoding with RMT on ESP32

This example demonstrates how to configure an RMT channel on the ESP32 to receive an infrared signal from a specified GPIO pin and decode it into a usable format. The example showcases how to set
up the RMT receiver, handle the incoming signal, and convert it into a binary value that represents the transmitted IR code.

  'RMT example on IR signal decoding    Explanation of the Example
  pin.mode 42, input
  rmt.Setup_RX 4,42,80    1. Configure the GPIO Pin for Input:

   dim rx(64)    - pin.mode 42, input sets GPIO pin 42 as an input pin. This pin will receive the infrared signal
   onInfrared doRMT    from the IR sensor or receiver module.
   wait    2. Setup RMT Receiver:
- rmt.Setup_RX 4,42,80 configures the RMT channel 4 for receiving mode on GPIO pin 42 with a
clock divider (clk_div) of 80. This sets up the RMT module to capture incoming pulses on the
   doRMT:
specified pin.
   t = millis    3. Define an Array for Storing Received Data:
   rmt.decode rx()    - dim rx(64) declares an array rx with a size of 64 to store the received data items. Each entry
   print "RMT", ubound(rx()), millis-t    in this array will hold information about the pulse width and levels captured by the RMT
   res=0    receiver.
   for z=0 to ubound(rx())    4. Set Up an Event Handler for Infrared Signals:
     'print z, rx(z,0), rx(z,1), rx(z,2), rx(z,3)    - onInfrared doRMT sets up an event handler named doRMT to be triggered when an IR signal
     t1 = rx(z,3)    is detected.
     res = (res << 1) + (t1>1000)    5. Wait for IR Signal:
   next z    - The wait command puts the system in a waiting state until the IR signal is received, and the
   print "code final", hex$(res), millis-t    doRMT handler is triggered.
   return    6. Handle the IR Signal (doRMT Function):
- Capture Start Time: t = millis records the current time in milliseconds to measure the
duration of the decoding process.
           - Decode Received Data: rmt.decode rx() decodes the captured data items and stores them in the rx array.
           - Print Decoding Results: print "RMT", ubound(rx()), millis-t prints the number of items in the rx array and the time taken to decode the signal.
           - Extract Data Bits from the Received Signal:
■ Initialise a result variable res to 0.
■ Loop through each item in the rx array:
■ t1 = rx(z,3) retrieves the duration of the low level for each pulse.
■ res = (res << 1) + (t1>1000) shifts the result by one bit and adds 1 if the duration t1 is greater than 1000 ticks, or adds 0 otherwise.
           - Print Final Decoded Code: print "code final", hex$(res), millis-t displays the final decoded value in hexadecimal format and the total decoding time.

Key Features of This Example

   - IR Signal Reception and Decoding: The example demonstrates the use of the ESP32's RMT module to receive an infrared signal, store it in an array, and decode it into a binary code.
   - Timing Analysis: By measuring the time taken to decode the signal, the example provides insights into the efficiency of the decoding process.
   - Bitwise Operations for Decoding: The example uses bitwise operations to efficiently extract data bits from the received signal based on pulse durations.

Memory Block Usage

   - This example uses a single RMT channel (4) for receiving the IR signal. Since the rx array is defined with 64 items, it fits within the default memory block size allocated for a single RMT channel.

Key Configuration Parameters for Reception

   - Filter Enable and Threshold:
            - The RMT receiver can filter out noise or unwanted short pulses by setting the filter_en parameter.
            - The filter threshold filter_ticks_thresh determines the minimum duration a pulse must have to be considered valid. Pulses shorter than this will be ignored.
   - Idle Threshold:
            - The idle_threshold is used to detect when the signal becomes idle. Pulses longer than this threshold are considered idle, which helps in recognizing the end of a transmission.
   - Carrier Demodulation (Optional):
            - If the input signal is modulated with a carrier frequency, the RMT receiver can demodulate it using settings such as carrier_rm, carrier_freq_hz, carrier_duty_percent, and carrier_level.

Applications

This example is useful for:

   - Infrared Remote Control Systems: Decoding commands sent from an IR remote control.
   - Sensor Data Reception: Receiving data from sensors that use infrared communication.
   - Wireless Communication Protocols: Implementing custom communication protocols using IR signals.

By leveraging the ESP32's RMT module, this example shows how to efficiently receive and process IR signals for a wide range of applications.
