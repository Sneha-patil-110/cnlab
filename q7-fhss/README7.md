# Frequency Hopping Spread Spectrum (FHSS)

## 1. Sender Code

#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>

#define PORT 8080
#define MAX_DATA 1100

int main()
{
    int client_fd;
    struct sockaddr_in server;

    char data[MAX_DATA];
    char signal[MAX_DATA];

    int frequency[8] = {
        200, 300, 400, 500,
        600, 700, 800, 900
    };

    int hop[8] = {3, 6, 1, 5, 2, 7, 4, 0};

    int i;
    int dataCount;

    client_fd = socket(AF_INET, SOCK_STREAM, 0);

    if(client_fd < 0)
    {
        printf("Socket creation failed\n");
        return 1;
    }

    printf("Socket created successfully\n");

    server.sin_family = AF_INET;
    server.sin_port = htons(PORT);
    server.sin_addr.s_addr = inet_addr("127.0.0.1");

    if(connect(client_fd,
               (struct sockaddr *)&server,
               sizeof(server)) < 0)
    {
        printf("Connection failed\n");
        close(client_fd);
        return 1;
    }

    printf("Connected to server\n");

    printf("\nEnter binary data: ");
    scanf("%s", data);

    dataCount = strlen(data);

    printf("\nFHSS Transmission:\n");

    for(i = 0; i < dataCount; i++)
    {
        int hopIndex;
        int freq;

        hopIndex = hop[i % 8];

        freq = frequency[hopIndex];

        printf("Bit = %c  Hop = %d  Frequency = %d kHz\n",
               data[i],
               hopIndex,
               freq);

        signal[i * 2] = data[i];

        signal[i * 2 + 1] = hopIndex + '0';
    }

    signal[dataCount * 2] = '\0';

    send(client_fd,
         signal,
         strlen(signal),
         0);

    printf("\nFHSS data sent successfully\n");

    close(client_fd);

    return 0;
}

## 2. Receiver Code

#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>

#define PORT 8080
#define MAX_DATA 1100

int main()
{
    int server_fd, client_fd;
    struct sockaddr_in server, client;

    char received[MAX_DATA];
    char recovered[MAX_DATA];

    int frequency[8] = {
        200, 300, 400, 500,
        600, 700, 800, 900
    };

    int hop[8] = {3, 6, 1, 5, 2, 7, 4, 0};

    int i;
    int dataCount;
    int bitCount = 0;

    socklen_t client_len = sizeof(client);

    server_fd = socket(AF_INET, SOCK_STREAM, 0);

    if(server_fd < 0)
    {
        printf("Socket creation failed\n");
        return 1;
    }

    printf("Socket created successfully\n");

    server.sin_family = AF_INET;
    server.sin_port = htons(PORT);
    server.sin_addr.s_addr = INADDR_ANY;
\
    if(bind(server_fd,
            (struct sockaddr *)&server,
            sizeof(server)) < 0)
    {
        printf("Bind failed\n");
        close(server_fd);
        return 1;
    }

    printf("Bind successful\n");

    /* Listen */
    listen(server_fd, 5);

    printf("Waiting for client...\n");

    client_fd = accept(server_fd,
                       (struct sockaddr *)&client,
                       &client_len);

    if(client_fd < 0)
    {
        printf("Accept failed\n");
        close(server_fd);
        return 1;
    }

    printf("Client connected\n");

    memset(received, 0, sizeof(received));

    recv(client_fd,
         received,
         sizeof(received) - 1,
         0);

    dataCount = strlen(received);

    printf("\nReceived FHSS Data:\n");


    for(i = 0; i < dataCount; i = i + 2)
    {
        int bit;
        int hopIndex;

        bit = received[i] - '0';
        hopIndex = received[i + 1] - '0';

        printf("Bit = %d  Frequency = %d kHz\n",
               bit,
               frequency[hopIndex]);
    }


    for(i = 0; i < dataCount; i = i + 2)
    {
        int bit;
        int hopIndex;

        bit = received[i] - '0';
        hopIndex = received[i + 1] - '0';

        if(hopIndex == hop[bitCount % 8])
        {
            recovered[bitCount++] = bit + '0';
        }
    }

    recovered[bitCount] = '\0';

    printf("\nRecovered Data: %s\n", recovered);

    close(client_fd);
    close(server_fd);

    return 0;
}
## 3. Sender Code Explanation

1. **Header Files:** The program includes the required header files for input/output operations, string handling, socket programming and network communication.

2. **Variable Declaration:** `server_socket` is used to create the server socket, while `client_socket` handles the connected receiver. `data` stores the message `HELLOWORLD`, and `hop[]` stores the frequency hopping sequence.

3. **Socket Creation:** The `socket()` function creates a TCP socket using `AF_INET` for IPv4 and `SOCK_STREAM` for TCP communication.

4. **Server Address Configuration:** The program sets the address family to IPv4, the port number to `9000` and the IP address to `INADDR_ANY`.

5. **Binding:** The `bind()` function assigns the specified port number and address to the server socket.

6. **Listening:** The `listen()` function makes the sender ready to accept incoming receiver connections. Here, `5` represents the maximum pending connection queue length.

7. **Accepting Connection:** The `accept()` function accepts the connection request from the receiver and creates a new socket for communication.

8. **Frequency Hopping Sequence:** The array `hop[] = {2,0,3,1}` defines the order in which frequencies are selected. The sequence repeats after every four characters.

9. **Sending Data:** A `for` loop runs through every character of the message. The `sprintf()` function creates a message containing the selected frequency and character. The `send()` function transmits this message to the receiver.

10. **Time Delay:** The `sleep(1)` function introduces a delay of one second between transmissions to demonstrate the frequency hopping process.

11. **Closing Sockets:** Finally, the `close()` function closes both the client socket and server socket.

## 4. Receiver Code Explanation

1. **Header Files:** The receiver includes the required header files for input/output operations, string handling, socket programming and network communication.

2. **Variable Declaration:** `client_socket` is used to create the receiver socket, while `server_addr` stores the sender's address information. `msg` stores the received message, and `hop[]` contains the frequency hopping sequence.

3. **Socket Creation:** The `socket()` function creates a TCP socket using `AF_INET` and `SOCK_STREAM`.

4. **Server Address Configuration:** The program sets the address family to IPv4, the port number to `9000` and the server IP address to `127.0.0.1`, which represents localhost.

5. **Connection Establishment:** The `connect()` function establishes a connection with the sender using the specified server address and port number.

6. **Frequency Hopping Sequence:** The receiver uses the same hopping sequence `{2,0,3,1}` as the sender to identify the frequency associated with each received character.

7. **Receiving Data:** A `for` loop runs 10 times because the sender transmits 10 characters. The `recv()` function receives each message sent by the sender and stores it in the `msg` array.

8. **Displaying Received Data:** The `printf()` function displays the frequency on which the receiver is listening along with the received message. The expression `hop[i%4]` repeats the frequency hopping sequence after every four characters.

9. **Closing Socket:** Finally, the `close()` function closes the receiver socket and terminates the program.

## Conclusion

Frequency Hopping Spread Spectrum (FHSS) is a communication technique in which the sender and receiver switch between different frequencies according to a predefined hopping sequence. In this program, the sender transmits the message `HELLOWORLD` using the frequency sequence `{2,0,3,1}`, and the receiver follows the same sequence to display the received data.
