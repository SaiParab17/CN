# Practical: Error Detection and Correction for 16-Bit Data Using Hamming Code

## 1. Sender Code

```c

#include <stdio.h>
#include <string.h>
#include <stdlib.h>
#include <unistd.h>
#include <arpa/inet.h>

int main()
{
    int sock;
    struct sockaddr_in server;

    char *hamming;
    int length;

    printf("Enter length of Hamming code: ");
    scanf("%d", &length);

    hamming = (char *)malloc((length + 1) * sizeof(char));

    if (hamming == NULL)
    {
        printf("Memory allocation failed\n");
        return 1;
    }

    printf("Enter Hamming code: ");
    scanf("%s", hamming);

    sock = socket(AF_INET, SOCK_STREAM, 0);

    server.sin_family = AF_INET;
    server.sin_port = htons(8080);
    server.sin_addr.s_addr = inet_addr("127.0.0.1");

    // Connect to receiver
    connect(sock,
            (struct sockaddr *)&server,
            sizeof(server));

    // Send length first
    send(sock, &length, sizeof(length), 0);

    // Send Hamming code
    send(sock, hamming, strlen(hamming) + 1, 0);

    printf("\nHamming code sent: %s\n", hamming);

    close(sock);
    free(hamming);

    return 0;
}

```

## 2. Receiver Code

```c

#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>

int main()
{
    int server_sock, client_sock;
    struct sockaddr_in server, client;
    socklen_t size = sizeof(client);

    char *hamming;
    int length;

    int c1, c2, c4, c8, c16;
    int error_position;

    // Create socket
    server_sock = socket(AF_INET, SOCK_STREAM, 0);

    server.sin_family = AF_INET;
    server.sin_port = htons(8080);
    server.sin_addr.s_addr = INADDR_ANY;

    // Bind
    bind(server_sock,
         (struct sockaddr *)&server,
         sizeof(server));

    // Listen
    listen(server_sock, 1);

    printf("Waiting for sender...\n");

    // Accept connection
    client_sock = accept(server_sock,
                         (struct sockaddr *)&client,
                         &size);

    // Receive length first
    recv(client_sock, &length, sizeof(length), MSG_WAITALL);

    hamming = (char *)malloc((length + 1) * sizeof(char));

    if (hamming == NULL)
    {
        printf("Memory allocation failed\n");
        return 1;
    }

    // Receive Hamming code
    recv(client_sock, hamming, length + 1, MSG_WAITALL);

    // Initialize parity bits
    c1 = 0;
    c2 = 0;
    c4 = 0;
    c8 = 0;
    c16 = 0;

    // Calculate parity
    for (int i = 0; i < length; i++)
    {
        int bit = hamming[i] - '0';
        int position = i + 1;

        if (position & 1)
            c1 += bit;

        if (position & 2)
            c2 += bit;

        if (position & 4)
            c4 += bit;

        if (position & 8)
            c8 += bit;

        if (position & 16)
            c16 += bit;
    }

    // Calculate even parity
    c1 = c1 % 2;
    c2 = c2 % 2;
    c4 = c4 % 2;
    c8 = c8 % 2;
    c16 = c16 % 2;

    printf("\nReceived Hamming code: %s\n", hamming);

    printf("C1  = %d\n", c1);
    printf("C2  = %d\n", c2);
    printf("C4  = %d\n", c4);
    printf("C8  = %d\n", c8);
    printf("C16 = %d\n", c16);

    // Calculate error position
    error_position = c1 + (2 * c2) + (4 * c4)
                       + (8 * c8) + (16 * c16);

    if (error_position == 0)
    {
        printf("\nNo error detected\n");
    }
    else if (error_position <= length)
    {
        printf("\nError detected at position: %d\n",
               error_position);

        // Correct the error
        if (hamming[error_position - 1] == '0')
            hamming[error_position - 1] = '1';
        else
            hamming[error_position - 1] = '0';

        printf("Corrected Hamming code: %s\n", hamming);
    }
    else
    {
        printf("\nInvalid error position\n");
    }

    close(client_sock);
    close(server_sock);
    free(hamming);

    return 0;
}

```

## 3. Sender Code Explanation

1. Header Files: The program includes header files for input/output, memory allocation, string handling, and socket programming. These are required for taking input and communicating with the receiver.

2. Variable Declaration: sock creates the socket, and server stores the receiver's address details. hamming stores the input Hamming code, while length stores its total number of bits.

3. Input Length: The sender asks the user to enter the length of the Hamming code using scanf().

4. Dynamic Memory Allocation: The malloc() function dynamically allocates memory for the Hamming code. It allocates length + 1 bytes to also store the null character.

5. Memory Checking: The if condition checks whether memory allocation was successful. If memory allocation fails, the program displays an error message and terminates.

6. Input Hamming Code: The sender accepts the Hamming code from the user and stores it in the dynamically allocated hamming array.

7. Socket Creation: The socket() function creates a TCP socket for communication between sender and receiver.

8. Address Setup: The receiver's IP address is set to 127.0.0.1, and the port number is set to 8080.

9. Connection: The connect() function establishes a TCP connection with the receiver.

10. Sending Length: The send() function first sends the length of the Hamming code to the receiver. This helps the receiver allocate the required memory.

11. Sending Hamming Code: The second send() function transfers the actual Hamming code to the receiver along with its null character.

12. Closing Socket: Finally, close() closes the socket, and free() releases the dynamically allocated memory.

## 4. Receiver Code Explanation

1. Header Files: The receiver includes header files for input/output, memory allocation, string handling, and socket programming. These are required for receiving data and performing error detection.

2. Variable Declaration: server_sock creates the main socket, and client_sock handles the accepted connection. hamming stores the received code, while length stores its size. c1, c2, c4, c8, and c16 calculate parity values.

3. Socket Creation: The socket() function creates a TCP socket for communication between sender and receiver.

4. Address Setup: The receiver uses port number 8080. INADDR_ANY allows it to accept connections through any available network interface.

5. Bind: The bind() function attaches the socket to the specified port number and IP address.

6. Listen: The listen() function makes the receiver ready to accept incoming connection requests from the sender.

7. Accept: The accept() function accepts the connection request from the sender and creates a separate client socket for communication.

8. Receiving Length: The recv() function first receives the length of the Hamming code sent by the sender. MSG_WAITALL helps receive the requested number of bytes before returning.

9. Dynamic Memory Allocation: The malloc() function allocates memory according to the received Hamming code length. The if condition checks whether memory allocation was successful.

10. Receiving Hamming Code: The recv() function receives the actual Hamming code and stores it in the dynamically allocated hamming array.

11. Initializing Parity Bits: All parity variables (c1, c2, c4, c8, c16) are initialized to zero before calculating parity.

12. Calculating Parity: The for loop checks every bit of the received Hamming code. The position variable identifies the current bit position, and the conditions determine which parity groups include that position. The corresponding bit is added to each selected parity variable.

13. Calculating Even Parity: Each parity variable is divided by 2 using the modulo operator %. This gives 0 for an even number of 1s and 1 for an odd number of 1s.

14. Displaying Parity Bits: The program displays the received Hamming code and all five calculated parity values.

15. Finding Error Position: The program calculates the error position using the weighted sum of parity values. The formula is c1 + 2*c2 + 4*c4 + 8*c8 + 16*c16.

16. Error Detection: If the calculated error position is zero, no error is detected. Otherwise, the program checks whether the error position is within the Hamming code length.

17. Error Correction: If an error is detected, the program accesses the incorrect bit using hamming[error_position - 1] and flips it from 0 to 1 or from 1 to 0.

18. Displaying Corrected Code: Finally, the program displays the corrected Hamming code. If the calculated position exceeds the code length, it displays an invalid error position message.

19. Closing Sockets: The close() function closes both sockets, and free() releases the dynamically allocated memory.

5. Simple Sample Inputs and Outputs
Let's use a 7-bit Hamming code for practical demonstration.
Example 1: No Error
Sender input
Enter length of Hamming code: 7
Enter Hamming code: 0110011


Sender output
Hamming code sent: 0110011



Receiver output
Waiting for sender...

Received Hamming code: 0110011

C1  = 0
C2  = 0
C4  = 0
C8  = 0
C16 = 0

No error detected


No error detected

Example 2: Single-Bit Error
Here, we intentionally change the 5th bit from 0 to 1.
Sender input
Enter length of Hamming code: 7
Enter Hamming code: 0110111


Sender output
Hamming code sent: 0110111



Receiver output
Waiting for sender...

Received Hamming code: 0110111

C1  = 1
C2  = 0
C4  = 1
C8  = 0
C16 = 0

Error detected at position: 5
Corrected Hamming code: 0110011

## 5. Conclusion

The Hamming code technique was implemented using TCP socket programming for error detection and correction. Five parity bits are used for 16 data bits. The receiver calculates the error position using XOR operations and corrects a single-bit error in the received Hamming code.