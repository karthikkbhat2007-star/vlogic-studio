# VLogic Studio

Write Verilog, inspect waveforms and RTL schematics, and operate your design on a virtual FPGA board. VLogic Studio runs locally on Windows x64 using Icarus Verilog for simulation and Yosys for synthesis.

**[Download the Windows installer](https://github.com/karthikkbhat2007-star/vlogic-studio/releases/latest)**

## Try a half adder

1. Download and run **VLogic-Studio-x64.msi**, then open **VLogic Studio** from Start. The installer includes the editor and HDL tools.
2. Open **Examples**, select **Half adder**, and create a project in your Documents folder.
3. Choose **Simulate** to run the testbench. Click the waveform to read each signal at the cursor.
4. Open **Virtual Board**, check the pin mapping, and choose **Program Board**. Turn on SW0 and SW1 together. The sum on LED0 goes low and the carry on LED1 goes high.

![Half-adder simulation with both switches on, LED0 low and LED1 high](docs/images/half-adder-board.png)

## Explore a design

| Workspace | What you can do |
| --- | --- |
| Editor | Start blank, add modules and testbenches, and jump from compiler diagnostics to source lines. |
| Waveforms | Compare behavioral and synthesized simulations, measure time between cursors, and export VCD, SVG or PNG. |
| RTL schematic | Expand module instances, follow buses, and inspect gate and multiplexer symbols. |
| Virtual board | Map up to 40 switches and 32 LEDs, drive seven-segment displays, and step or pause the clock. |
| Truth table | Inspect simulated input and output values. For a wide design such as a 16-bit ALU, jump directly to a range of input combinations. |
| Lab report | Export a PDF or DOCX with code, measured results, diagrams and your own conclusion. |

## Compatibility and licensing

Version 0.1.0 was installed and tested on Windows 11 x64. Windows 10 x64 and fresh Windows installations await independent verification. Use HDL you wrote or reviewed. The native HDL tools run under your Windows account.

The original VLogic Studio code is [MIT licensed](LICENSE). The MSI includes notices and source materials for its third-party components. Release assets and their verification details are available in [Releases](https://github.com/karthikkbhat2007-star/vlogic-studio/releases).
