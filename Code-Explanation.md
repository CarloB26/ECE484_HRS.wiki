![image](https://github.com/CarloB26/ECE484_HRS/assets/153125389/99c9cfa8-8d50-4ae2-955b-3a69a95a4a7d)

This line of code sets a specific bit in the ADC Control and Status Register A. 

![image](https://github.com/CarloB26/ECE484_HRS/assets/153125389/1392a1e5-7995-48d6-a79e-1750821ef42e)

setupADC() function is likely setting up and initializing the Analog-to-Digital Converter (ADC) module in a microcontroller.

> ADMUX = (1 << REFS0) | (1 << MUX0) | (1 << MUX2);: This line configures the ADC Multiplexer Selection Register (ADMUX). It sets the reference voltage (REFS0), which determines the reference voltage for the ADC conversion. 

> ADCSRA = (1 << ADEN) | (1 << ADIE) | (1 << ADPS0) | (1 << ADPS1) | (1 << ADPS2);: This line configures the ADC Control and Status Register A (ADCSRA). It enables the ADC (ADEN), enables ADC interrupt (ADIE), and sets the ADC prescaler (ADPS0, ADPS1, and ADPS2). The prescaler determines the division factor applied to the system clock to produce the ADC clock, which must be within a certain range for accurate ADC conversions.

> DIDR0 = (1 << ADC5D);: This line configures the Digital Input Disable Register (DIDR0). It disables the digital input buffer on the pin connected to the ADC (ADC5D). This is often done to reduce power consumption and prevent interference from digital signals on the analog input pin.

> startConversion();: This line calls the startConversion() function, which initiates an ADC conversion.

![image](https://github.com/CarloB26/ECE484_HRS/assets/153125389/d754b0e4-b4bf-4990-b95b-e3134b109776)

This initSerialPort() function is used to initialize a serial port (UART - Universal Asynchronous Receiver/Transmitter) in a microcontroller.

> UCSR0B = 0x08;: This line configures the Control and Status Register B (UCSR0B) for UART communication. Specifically, it sets the TXEN0 bit to 1, enabling the UART transmitter. This means that the microcontroller is configured to be able to transmit data through the UART communication protocol.

> UCSR0C = 0x06;: This line configures the Control and Status Register C (UCSR0C) for UART communication. It sets the character size (UCSZ01 and UCSZ00) to 1, 1, which represents an 8-bit data frame size. This means that each transmitted data frame will consist of 8 bits: 1 start bit, 8 data bits, and 1 stop bit.

> UBRR0L = 0x67;: This line sets the value of the UART Baud Rate Register Low (UBRR0L) to 0x67, which corresponds to a baud rate of 9600 when used in conjunction with the specific clock frequency of the microcontroller. This sets the communication speed of the UART port to 9600 bits per second.

![image](https://github.com/CarloB26/ECE484_HRS/assets/153125389/1b00bf89-2069-4ae7-b29e-fcdad1b9c18a)

sendData() function is likely used to transmit a single character over a UART (Universal Asynchronous Receiver/Transmitter) serial port in a microcontroller.

> void sendData(unsigned char character): This is the function signature. It declares a function named sendData that takes a single argument character of type unsigned char. This function is intended to send this character over the UART serial port.

> while (!(UCSR0A & (1<<UDRE0)));: This line implements a busy-wait loop, which waits until the UART Data Register Empty (UDRE0) bit in the UART Control and Status Register A (UCSR0A) becomes set. This bit indicates that the transmit buffer is empty and ready to accept new data for transmission. The expression (1 << UDRE0) shifts the value 1 left by the bit position represented by UDRE0. The !(UCSR0A & (1<<UDRE0)) condition checks if the UDRE0 bit is not set in UCSR0A, meaning the transmit buffer is not empty yet.

> UDR0 = character;: This line assigns the value of character to the UART Data Register (UDR0). This register holds the data to be transmitted over the UART serial port. By writing to this register, the microcontroller initiates the transmission of the specified character.

![image](https://github.com/CarloB26/ECE484_HRS/assets/153125389/8945bc4d-2135-4438-b7fa-9b6895e990c8)

main() function initializes the serial port and ADC, enables interrupts, then enters an infinite loop. Inside the loop, it converts a floating-point number to a string, sends it over the serial port, and then waits for 1.5 seconds before repeating the process. 

> sei();: This function enables global interrupts. This is typically required if the program uses interrupts to handle asynchronous events.

> delay_ms(1500);: This function call introduces a delay of 1500 milliseconds. It pauses the execution of the program for the specified duration.

> while (1): This is an infinite loop, which means the code inside it will execute repeatedly until the program is manually stopped or reset.

> dtostre(output, buffer, 7, 0);: This function converts the floating-point number output to a string representation stored in the buffer array. It likely formats the number with a total width of 7 characters and 0 decimal places.

> serialWrite(buffer);: This function call sends the content of the buffer array over the serial port (UART). It transmits the string representation of the floating-point number converted in the previous step.

![image](https://github.com/CarloB26/ECE484_HRS/assets/153125389/9b687065-48e1-4a9c-a561-c39dd7d45f73)

serialWrite() function is designed to transmit a string of characters (terminated by a null character \0) over a UART (Universal Asynchronous Receiver/Transmitter) serial port.

> void serialWrite(char c[]): This function signature declares a function named serialWrite that takes an array of characters (char c[]) as its parameter. This array represents the string of characters to be transmitted over the serial port.

> for(uint16_t i = 0; i < strlen(c); i++) {
>  
>  sendData(c[i]);
> }

> This loop iterates over each character in the c array until it reaches the null terminator ('\0'). For each character, it calls the sendData() function to transmit it over the serial port.

> sendData('\n');

> sendData('\r');

> After transmitting all characters in the string, this code sends a newline ('\n') and a carriage return ('\r') character. The newline character moves the cursor to the beginning of the next line, and the carriage return character moves the cursor to the beginning of the current line.

![image](https://github.com/CarloB26/ECE484_HRS/assets/153125389/66349f43-bb7c-49a5-b1ef-c6c59a2cc2c3)

ISR(USART_TX_vect): This ISR is triggered when a UART transmission is completed, indicating that the transmit buffer is ready to accept new data.

> if(serialReadPos != serialWritePos): This condition checks if there is unread data in the serial buffer. It compares the position of the read pointer (serialReadPos) with the position of the write pointer (serialWritePos). If they are not equal, it means there is unread data in the buffer.

> UDR0 = serialBuffer[serialReadPos]: If there is unread data in the buffer, this line sends the next character from the serial buffer (serialBuffer) to the UART Data Register (UDR0). This character will be transmitted over the UART.

> serialReadPos++;: after sending the character, the read pointer (serialReadPos) is incremented to point to the next character in the buffer.

> if (serialReadPos >= TX_BUFFER_SIZE) {

>   serialReadPos++;
> }

> This condition checks if the read pointer has reached or exceeded the size of the transmit buffer (TX_BUFFER_SIZE). If it has, it increments the read pointer further. This logic seems incorrect as it should reset the read pointer back to the beginning of the buffer when it reaches the end. 

![image](https://github.com/CarloB26/ECE484_HRS/assets/153125389/a73f896b-2d7e-4fb9-9984-9d11bacfdf22)

ISR(ADC_vect): It is triggered when an ADC conversion is completed.

> output = ADC;: This line reads the digital value of the most recent ADC conversion result from the ADC Data Register (ADC) and stores it in the variable output. The ADC typically converts an analog input voltage into a digital value, which is then stored in this register. 

> startConversion();: After reading the ADC value, this line initiates a new ADC conversion by calling the startConversion() function. This function likely triggers the start of a new ADC conversion cycle, allowing the ADC to sample a new analog input signal and convert it to a digital value.