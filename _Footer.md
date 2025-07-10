
# What is a Serial Terminal?

## Basics

A **serial terminal** is a window that outputs data **line-by-line** from a device connected to your computer. This data appears as strings.

![Serial Terminal Window](C:\Users\fletc\Downloads\Picture2.png)

### Identifying the COM Port

There are many ports available, but the one associated with your device is known as the **COM port**. You can find it in **Device Manager** under the **Ports** tab.

![Device Manager View](uart_image_1_2.png)

### Serial Parameters

Each serial connection must have the correct parameters for proper communication:

- **COM Port**
- **Baud Rate**
- **Data Bits**
- **Stop Bit**
- **Parity Bit**
- **Flow Control**

> Note: The stop bit is usually set to `1`, and flow control is typically set to `None`.

![Serial Settings Example](uart_image_1_3.png)

### UART Communication

Serial data follows the **UART communication protocol**, meaning the data is sent **sequentially**, one bit at a time — hence “serial,” or “in series,” like a resistor series circuit.

- The **number of bits** in each sequence is defined by the **data bits**.
- A **stop bit** marks the end of each data sequence.
- The **baud rate** defines the speed of communication.

To learn more: _Search "UART communication protocol"_.

## Tools

### Using PuTTY

**PuTTY** is a popular terminal interface for accessing serial data.

![Picture1](https://github.com/user-attachments/assets/78337719-3e01-4f76-b125-faec28c1ddef)


> Refer to the PuTTY documentation in this project's GitHub repository.

## Reading Serial Data with Python

Install the `pyserial` library to interact with serial data:

```bash
pip install pyserial
```

### Example Script Structure

Start by importing and setting up the serial object:

```python
import serial

# Define serial parameters
COM_PORT = 'COM3'       # Replace with your port
BAUD_RATE = 9600        # Replace with your baud rate

ser = serial.Serial(COM_PORT, BAUD_RATE)
```

Make sure the above values match those found in **Device Manager**.

![COM Port Config Example](uart_image_2_2.jpeg)

### Parsing Each Line

Create a function to decode each line:

```python
def read_serial_data(serial_obj):
    while True:
        line = serial_obj.readline()
        decoded_line = line.decode('utf-8').strip()
        print(decoded_line)
```

This function:
- Runs **indefinitely** using a `while` loop
- **Reads** each incoming line
- **Decodes** it to a human-readable string



Once you’ve extracted the string, you can process it like any other string in Python.
