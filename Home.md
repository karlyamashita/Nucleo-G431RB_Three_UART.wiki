# Nucleo-G431RB_Three_UART

### This project will show how to create a 3 UART data structure with a ring buffer. 
* It demonstrates how to instantiate multiple UART ports using a data structure. 
* The project also shows how to check HAL status and to recover if HAL does return busy. 
* This project takes advantage of ST's **HAL_UARTEx_ReceiveToIdle_DMA** to receive a variable length packet. 
* This project also shows how to queue tx messages and send packets continuously using **HAL_UART_TxCpltCallback**. 

Note: The device that you are receiving data from should send with at least a 1 byte idle time in between each packet. If you design your transmitting device with a queue buffer instead of a large character buffer, then that works fine. For this example we are using Docklight which does idle between each packet it sends so it works perfectly. 

## Development board and Software: 
Nucleo-G431RB\
STM32CubeIDE 1.13.x

## Jumper wires needed to connect UART1 and UART3 to each other
![Nucleo-G431RB](https://github.com/karlyamashita/Nucleo-G431RB_Three_UART/assets/344712/5ae4dae2-ff43-4905-9725-ae7bec9291c0)

## When starting a new project
Be sure to enable the NVIC for each UART peripheral\
![EnableNVIC](https://github.com/karlyamashita/Nucleo-G431RB_Three_UART/assets/344712/e7ff61b3-0e46-4e0b-bf36-1f7e07e6982c)\

You need to add DMA channel for Rx and Tx. Leave all else as default.\
![DMA settings](https://github.com/karlyamashita/Nucleo-G431RB_Three_UART/assets/344712/0c558164-3e60-47c1-ae69-a76a714678b8)


## The UART Data Structure
In UART_DMA_Handler.h is the UART data structure(s).

``` C
#define UART_DMA_CHAR_SIZE 128 // we can receive up to 128 bytes for each queue. This value can be adjusted for your application.
#define UART_DMA_QUEUE_SIZE 4 // we can hold up to 4 packets in a queue array. This value can be increased if needed.

typedef struct
{
	uint8_t data[UART_DMA_DATA_SIZE];
	uint32_t size;
}UART_DMA_Data; // this is used in queue structure

typedef struct
{
	UART_HandleTypeDef *huart;
	struct
	{
		UART_DMA_Data queue[UART_DMA_QUEUE_SIZE];
		UART_DMA_Data *msgToParse;
		RING_BUFF_STRUCT ptr;
		uint32_t queueSize;
		HAL_StatusTypeDef hal_status;
	}rx;
	struct
	{
		UART_DMA_Data queue[UART_DMA_QUEUE_SIZE];
		RING_BUFF_STRUCT ptr;
		uint32_t queueSize;
		bool txPending;
	}tx;
}UART_DMA_QueueStruct;
```

***huart** is the pointer to the uart instance.\
In **rx** structure
+ **queue** is an array of the structure **UART_DMA_Data.**
+ ***msgToParse** is a pointer to the **queue** which is assigned when there is a new message when you call **UART_DMA_MsgRdy().**
+ **ptr** is the ring buffer pointer to **queue**. RingBuffer.c/h are the reference files.
+ **queueSize** is optional but is assigned the queue size so you don't have to remember the #define name of **UART_DMA_QUEUE_SIZE**, or what ever define name you may use. The queueSize can be increased if needed.
+ **HAL_Status** is the status when **HAL_UARTEx_ReceiveToIdle_DMA** is called. This is check in main while loop. If not HAL_OK, will attempt to call **HAL_UARTEx_ReceiveToIdle_DMA** again.

In **tx** structure
+ pretty much the same as rx structure with same variable names. 


***

## Declare a new data variable
This is an example on how to declare a data structure instance. We'll name it **uart2** and we'll assign **huart2** to it's instance.  
```c
UART_DMA_QueueStruct uart2 =
{
	.huart = &huart2,
	.rx.queueSize = UART_DMA_QUEUE_SIZE,
	.tx.queueSize = UART_DMA_QUEUE_SIZE
};
```

***

So the tree view of the data structure will look like this. The images shows uart1 but it's the same as if it were uart2.

![rxdata](https://github.com/karlyamashita/Nucleo-G431RB_Three_UART/assets/344712/48155b1b-69d5-4684-83f8-320e65e989f5)


When we look at 1 of the rx queue's, we can see we have a data buffer that can hold up to 16 bytes define by **UART_DMA_CHAR_SIZE**

![rxqueue](https://github.com/karlyamashita/Nucleo-G431RB_Three_UART/assets/344712/6d6601a5-9b92-4c18-b221-fe1051fdc07f)

***

## Enabling Receive to Idle DMA
When we call **UART_DMA_EnableRxInterrupt**, we point to the rx queue we want the first packet to be saved to by the DMA.
* **msg->rx.ptr.index_IN** currently is 0, so first queue is index 0 or queue[0]
* We pass **UART_DMA_CHAR_SIZE** which is defined as 128, which is the biggest known packet you'll ever receive. We need to pass that argument as twice the size. We do this so that Half Callback is called which I'll explain later.
* We save the HAL status which will tell us if we successfully enabled the UART Receive interrupt. We'll check this status later in a polling routine.
```c
void UART_DMA_EnableRxInterrupt(UART_DMA_QueueStruct *msg)
{
	msg->rx.HAL_Status = HAL_UARTEx_ReceiveToIdle_DMA(msg->huart, msg->rx.queue[msg->rx.ptr.index_IN].data, UART_DMA_CHAR_SIZE * 2);
}
```

***

## When receiving data
Because we don't know what the length of a packet will be, two things can happen to get an interrupt. 
* If the packet that is received is exactly half the length of the **UART_DMA_CHAR_SIZE * 2** define, we get a half callback interrupt. Remember we passed the **HAL_UARTEx_ReceiveToIdle_DMA** the size of the maximum size data length we are looking for, times 2. 
* If the packet is less than **UART_DMA_CHAR_SIZE** we don't get the half complete callback, but instead we get an IDLE callback.
* By doing either of these, we know for sure we have a complete packet in our queue.\
 > **However...**
> * If we passed the argument to receive up to let's say 8 bytes, when we get a packet that is 4 bytes or 6 bytes, we'll get a Half Complete callback for the 4 bytes, which is fine. _Note: These are arbitrary numbers for reference only. Your project could be using 10's if not 100's of bytes, or even 1000's of bytes._
> * But for the 6 bytes we're going to get the Half Complete callback for the 1st 4 bytes. But now you have to figure out if the 4 bytes is actually 4 bytes or are there more bytes to complete the packet? The **Size** will indicate 4 bytes but is it a 4 byte packet? 
> * When the next 2 bytes are received it'll idle, so we get an IDLE callback. Now you'll have to check if the 2 bytes are part of the 1st Half Complete callback packet. You'll have to check the Size to determine if you need to append the bytes or are they separate packets? Now you're going to do more unnecessary coding. So doing Half Complete callback with a queue works best.

***

In the below code it shows how to check for which UART instance caused the interrupt. In either case, we can check the **Size** for the number of bytes received. Because it only takes a few handful of instructions to save the size, increment the pointer and enable the interrupt, which would be in the couple hundred nano seconds, if that. By the time the next byte is received which could be in the micro seconds, the HAL driver interrupt is enabled and will be ready for the next packet.
```c
void HAL_UARTEx_RxEventCallback(UART_HandleTypeDef *huart, uint16_t Size)
{
	if(huart == uart1.huart)
	{
		uart1.rx.queue[uart1.rx.ptr.index_IN].size = Size;
		RingBuff_Ptr_Input(&uart1.rx.ptr, UART_DMA_QUEUE_SIZE);
		UART_DMA_EnableRxInterrupt(&uart1);
	}
	else if(huart == uart2.huart)
	{
		uart2.rx.queue[uart2.rx.ptr.index_IN].size = Size;
		RingBuff_Ptr_Input(&uart2.rx.ptr, UART_DMA_QUEUE_SIZE);
		UART_DMA_EnableRxInterrupt(&uart2);
	}
	else if(huart == uart3.huart)
	{
		uart3.rx.queue[uart3.rx.ptr.index_IN].size = Size;
		RingBuff_Ptr_Input(&uart3.rx.ptr, UART_DMA_QUEUE_SIZE);
		UART_DMA_EnableRxInterrupt(&uart3);
	}

}
```

* The DMA will have saved the data to the appropriate queue so you don't have to copy the incoming buffer array to another array.
* Instead we call **RingBuff_Ptr_Input** to increment the queue pointer, then enable Rx Interrupt again for that UART instance. This will then point the DMA to the next queue to save the next packet to. So if **uart3.rx.ptr.index_IN** was **0**, then the index pointer is now **1** and so on. 
* Our first queue still holds the packet we received while any new packets will be saved to the next queue.
* Because we only needed to set the size received, increment the buffer pointer and enable Rx interrupts, we avoid copying from the incoming buffer to another parsing buffer. So we're in and out of the interrupt within nanoseconds.
> * But imagine if you didn't have a ring buffer? What if you have a buffer of 1024 bytes, and when you get an interrupt, you start copying the 1024 bytes to a parsing buffer. During that time you could have another packet of data being received. You'll going to miss some bytes as you're copying data. 

***

## How the Half Complete or IDLE callback works.
Let's assume we know we'll never get a packet greater than 8 bytes. (8 bytes for easy illustration, but your project could be 100's of bytes)
* Below you can see that if we set the **HAL_UARTEx_ReceiveToIdle_DMA** to receive 16 bytes, we will get a half callback when 8 bytes are received, like with the string \"SOFTWARE\".
* If any other packets that are received are less than 8 bytes, then we'll get an IDLE callback. Half Complete callback never interrupts with less than 8 bytes received. The callback will pass the **Size** of bytes that is in the buffer that was received prior to getting an interrupt.
* By doing this approach, you can ignore the Full Complete callback as that flag won't trigger.
* Even though you passed 16 bytes as an argument to the DMA, if you declared your data buffer as 8 bytes, the DMA will only save 8 bytes or less to each queue.
* By calling **HAL_UARTEx_ReceiveToIdle_DMA** again, we reset the DMA to start counting the incoming bytes at index 0.
* **Note:** To make it simple, if you know your maximum packet size is let's say 256 bytes, then set the HAL_UARTEx_ReceiveToIdle_DMA to receive 514 or (256 * 2) + 2 bytes. That way we only get IDLE callback. Half Complete callback won't be called because it's expecting 257 bytes.\
![DMA callback](https://github.com/karlyamashita/Nucleo-G431RB_Three_UART/assets/344712/f1a7d0a5-841c-4c42-a206-abec13f467c6)

***

## How to check if there are pending packets in the queue
In our PollingRoutine() we call **UART_Parse_2**.
* When **UART_DMA_MsgRdy** is called, it checks to see if there are new packets and uses **msgToParse** to point the correct queue index. **UART_DMA_MsgRdy()** does the hard work of pointing to the newest packet. That way you don't have to figure out the indexing yourself. If it returns true, then **msg->rx.msgToParse->data** is the data array holding the packet of data. You can use **msg->rx.msgToParse->size** to find the size of the packet. 
* In the below function I'm just verifying there is a new packet and just sending a message to UART2 as a reply. I then pass the packet I just received to UART1. Then UART1 will receive the same packet just like it did for UART2.  

```c
void UART_Parse_2(UART_DMA_QueueStruct * msg) // VCP
{
	if(UART_DMA_MsgRdy(msg))
	{
		NotifyUserDMA(&uart2, "UART2_RX Received from Docklight > PARSE > Out to UART1_TX >  Wired to UART3_RX", true);
		NotifyUserDMA(&uart1, (char*)msg->rx.msgToParse->data, false);
	}
}
```


***

## Check if Rx Interrupt is still enabled
Remember earlier when we called **HAL_UARTEx_ReceiveToIdle_DMA**, we save the HAL status in **msg->rx.HAL_Status**? We check this status in a polling routine. We call **UART_DMA_CheckRxInterruptErrorFlag** which will check the HAL status, reset it, and try to enable the interrupt again by calling **UART_DMA_EnableRxInterrupt**. If it returns HAL_BUSY then the HAL driver isn't set to receive an interrupt. So we keep repeating until the status is HAL_OK. This doesn't happen often, but the HAL driver can return HAL_BUSY, more so when using **HAL_UART_Receive_IT**. If you don't try recover from that, then you'll never get another Rx interrupt ever again. 
```c
void UART_DMA_CheckRxInterruptErrorFlag(UART_DMA_QueueStruct *msg)
{
	if(msg->rx.HAL_Status != HAL_OK)
	{
		msg->rx.HAL_Status = HAL_OK;
		UART_DMA_EnableRxInterrupt(msg);
	}
}
```

## Transmitting data
Whenever we want to transmit a message we call **UART_DMA_NotifyUser**. We add the message to the queue and immediately call **UART_DMA_SendMessage**. 
```c
void UART_DMA_NotifyUser(UART_DMA_QueueStruct *msg, char *str, uint32_t size, bool lineFeed)
{
	uint8_t strMsg[UART_DMA_DATA_SIZE] = {0};

    strcpy((char*)strMsg, str);
    
    if(lineFeed == true)
    {
    	strcat((char*)strMsg, "\r\n");
    	size += 2; // add 2 due to CR and LF
    }

    UART_DMA_TX_AddMessageToBuffer(msg, strMsg, size); // add message to queue

    UART_DMA_SendMessage(msg); // Try to send message if !msg->tx.txPending
}
```

If there is a message available in the queue then it'll set the flag **txPending**, then send the message using **HAL_UART_Transmit_DMA**. However, if there is a message pending then it'll abort trying to send the message in the queue and just exit.
```c
void UART_DMA_SendMessage(UART_DMA_QueueStruct * msg)
{
	if(msg->tx.ptr.cnt_Handle)
	{
		if(!msg->tx.txPending) // If no message is being sent then send message in queue
		{
			if(HAL_UART_Transmit_DMA(msg->huart, msg->tx.queue[msg->tx.ptr.index_OUT].data, msg->tx.queue[msg->tx.ptr.index_OUT].size) == HAL_OK)
			{
				msg->tx.txPending = true;
				RingBuff_Ptr_Output(&msg->tx.ptr, UART_DMA_QUEUE_SIZE);
			}
		}
	}
}
```
But as soon as the message is finished sending the HAL driver will call **HAL_UART_TxCpltCallback**. We clear the txPending flag. From there we call **UART_DMA_SendMessage** again that way messages in the Tx queue are constantly being sent in interrupt mode until the queue is empty.
```c
void HAL_UART_TxCpltCallback(UART_HandleTypeDef *huart)
{
	if(huart == uart1.huart)
	{
		uart1.tx.txPending = false;
		UART_DMA_SendMessage(&uart1);
	}
	else if(huart == uart2.huart)
	{
		uart2.tx.txPending = false;
		UART_DMA_SendMessage(&uart2);
	}
	else if(huart == uart3.huart)
	{
		uart3.tx.txPending = false;
		UART_DMA_SendMessage(&uart3);
	}
}
```


## Sample output from ST development board
In the screenshot we can see Docklight sending **Hello World** to the VCP or UART2. You can see the order of how the code checks UART2 for a new packet and sends it through another UART. So from UART2 to UART1, then UART1 to UART3, and finally UART3 to UART2 which Docklight repeats **Hello World**.

![image](https://github.com/karlyamashita/Nucleo-G431RB_Three_UART/assets/344712/07033d14-9d85-4cc0-a270-323293406c18)

## Tutorial concluded. 
If you found this tutorial helpful please subscribe to my YouTube channel [eebykarl](https://youtube.com/@eebykarl) and give me a shout out.

