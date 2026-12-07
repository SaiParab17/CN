# Bit Stuffing

## 1. Sender Code

```c

#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>

int main()
{
    int sock;
    struct sockaddr_in receiver;

    char data[100];
    char flag[] = "01111110";
    char stream[500];

    int i, j = 8;
    int count = 0;

    // Initialize starting flag
    strcpy(stream, flag);

    printf("Enter data bits: ");
    scanf("%99s", data);

    // Bit stuffing
    for(i = 0; data[i] != '\0'; i++)
    {
        stream[j++] = data[i];

        if(data[i] == '1')
        {
            count++;

            if(count == 5)
            {
                stream[j++] = '0';
                count = 0;
            }
        }
        else
        {
            count = 0;
        }
    }

    // Add ending flag
    strcpy(&stream[j], flag);

    printf("\nOriginal Data: %s\n", data);
    printf("Stuffed Stream: %s\n", stream);

    // Create TCP socket
    sock = socket(AF_INET, SOCK_STREAM, 0);

    receiver.sin_family = AF_INET;
    receiver.sin_port = htons(9000);
    receiver.sin_addr.s_addr = inet_addr("127.0.0.1");

    // Connect to receiver
    connect(sock,
            (struct sockaddr *)&receiver,
            sizeof(receiver));

    // Send stuffed stream
    send(sock, stream, strlen(stream) + 1, 0);

    printf("Stream sent to receiver.\n");

    close(sock);

    return 0;
}

```

## 2. Receiver Code

```c

#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>

int main()
{
    int sock, client;
    struct sockaddr_in receiver;

    char stream[500];
    char flag[] = "01111110";
    char data[500];

    int i = 0, j = 0;
    int count = 0;
    int length;

    // Create TCP socket
    sock = socket(AF_INET, SOCK_STREAM, 0);

    receiver.sin_family = AF_INET;
    receiver.sin_port = htons(9000);
    receiver.sin_addr.s_addr = INADDR_ANY;

    // Bind
    bind(sock,
         (struct sockaddr *)&receiver,
         sizeof(receiver));

    // Listen
    listen(sock, 5);

    printf("Waiting for sender...\n");

    // Accept connection
    client = accept(sock, NULL, NULL);

    // Receive stuffed frame
    int received = 0, n;

    while(received < sizeof(stream) - 1)
    {
        n = recv(client, stream + received,
                 sizeof(stream) - 1 - received, 0);

        if(n <= 0)
            break;

        received += n;

        if(memchr(stream, '\0', received) != NULL)
            break;
    }

    stream[received] = '\0';

    printf("\nReceived Stream: %s\n", stream);

    length = strlen(stream);

    while(1)
    {
        // Find starting flag
        while(stream[i] != '\0' &&
              strncmp(&stream[i], flag, 8) != 0)
        {
            i++;
        }

        // No more flags found
        if(stream[i] == '\0')
            break;

        i = i + 8;
        j = 0;
        count = 0;

        // Read data until ending flag
        while(i < length)
        {
            // Check ending flag
            if(i + 8 <= length &&
               strncmp(&stream[i], flag, 8) == 0)
            {
                break;
            }

            // Store current bit
            data[j++] = stream[i];

            if(stream[i] == '1')
            {
                count++;

                if(count == 5)
                {
                    // Skip stuffed 0
                    i++;
                    count = 0;
                }
            }
            else
            {
                count = 0;
            }

            i++;
        }

        data[j] = '\0';

        printf("Received Data: %s\n", data);

        // Skip ending flag
        i = i + 8;
    }

    close(client);
    close(sock);

    return 0;
}

```

## 3. Sender Code Explanation

1. Header Files: The program includes header files for input/output, string handling, and socket programming. These are required for reading data and communicating with the receiver.

2. Variable Declaration: sock creates the socket, and receiver stores the receiver's address details. data stores the original input bits, while stream stores the complete stuffed stream. flag stores the special flag pattern, and count tracks consecutive 1s.

3. Starting Flag: The strcpy() function copies the starting flag 01111110 into the stream. Since the flag contains 8 bits, j is initialized to 8.

4. Input: The sender asks the user to enter the original data bits using scanf().

5. Bit Stuffing: The program reads each data bit and copies it into the stream. Whenever five consecutive 1s are found, an extra 0 is inserted, and the counter is reset. If a 0 is found, the counter is also reset.

6. Ending Flag: The strcpy() function adds the ending flag 01111110 after the stuffed data to mark the completion of the frame.

7. Display: The program displays the original data and the final stuffed stream.

8. Socket Creation: The socket() function creates a TCP socket. The receiver's IP address is set to 127.0.0.1, and the port number is set to 9000.

9. Connection: The connect() function establishes a TCP connection with the receiver.

10. Sending Data: The send() function sends the complete stuffed stream to the receiver, including the starting and ending flags.

11. Closing Socket: Finally, close() closes the socket and terminates the sender program.

## 4. Receiver Code Explanation

1. Header Files: The receiver includes header files for input/output, string handling, and socket programming. These are required for receiving data and performing bit destuffing.

2. Variable Declaration: sock creates the main socket, and client handles the accepted connection. receiver stores the receiver's address details. stream stores the received stuffed stream, flag stores the special flag pattern, and data stores the original data after destuffing. count tracks consecutive 1s, while i and j manage array positions.

3. Socket Creation: The socket() function creates a TCP socket for communication between sender and receiver.

4. Address Setup: The receiver uses port number 9000. INADDR_ANY allows it to accept connections through any available network interface.

5. Bind: The bind() function attaches the socket to the specified port number and IP address.

6. Listen: The listen() function makes the receiver ready to accept incoming connection requests from the sender.

7. Accept: The accept() function accepts the connection request from the sender and creates a separate client socket for communication.

8. Receiving Stream: The recv() function receives the stuffed stream from the sender. The received data is stored in the stream array. The loop ensures that the complete stream is received, even if TCP delivers it in multiple parts. memchr() checks whether the terminating null character has arrived.

9. Finding Stream Length: The strlen() function calculates the length of the received stream. This length is used to process the stream safely.

10. Finding Starting Flag: The strncmp() function searches for the starting flag 01111110 in the received stream. Once found, i is increased by 8 to skip the starting flag.

11. Initializing Variables: The variable j is reset to 0 to store recovered data from the beginning. The count variable is also reset to track consecutive 1s.

12. Checking Ending Flag: The receiver uses strncmp() to check whether the ending flag 01111110 has been reached. If found, the loop stops processing the current frame.

13. Bit Destuffing: The receiver copies each data bit into the data array. Whenever five consecutive 1s are found, it skips the next bit because it is the extra stuffed 0 inserted by the sender. The counter is then reset. If a 0 is found, the counter is also reset.

14. Displaying Original Data: The receiver adds '\0' at the end of the recovered data and displays it using printf(). This gives the original data without stuffed bits.

15. Skipping Ending Flag: After processing the current frame, i is increased by 8 to skip the ending flag and search for another starting flag.

16. Closing Sockets: Finally, close() closes both the client socket and the main socket, and the receiver program terminates.

---

**Conclusion:** Bit Stuffing is a framing technique used to avoid confusion between data bits and the special flag pattern `01111110`. The sender inserts an extra `0` after every five consecutive `1`s, and the receiver removes this extra `0` to recover the original data.