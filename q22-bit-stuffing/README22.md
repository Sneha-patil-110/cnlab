# Bit Stuffing

## 1. Sender Code

#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>

int main()
{
    int sock;

    char data[400];
    char result[200];

    int i = 8;       // Skip starting FLAG
    int k = 0;
    int count = 0;

    struct sockaddr_in server;

    sock = socket(AF_INET, SOCK_STREAM, 0);

    server.sin_family = AF_INET;
    server.sin_port = htons(8082);
    server.sin_addr.s_addr = inet_addr("127.0.0.1");

    connect(sock, (struct sockaddr *)&server, sizeof(server));

    printf("Enter binary data: ");
    scanf("%199s", data);

    /* Send original data to server */
    send(sock, data, strlen(data) + 1, 0);

    /* Receive stuffed frame */
    int n = recv(sock, data, sizeof(data) - 1, 0);
    data[n] = '\0';

    printf("Received Stuffed Frame: %s\n", data);

    /*
       Start from i = 8
       because first 8 bits are FLAG
    */

    while (i < n - 8)
    {
        result[k++] = data[i];

        if (data[i] == '1')
        {
            count++;

            if (count == 5)
            {
                /*
                   Next bit is the stuffed 0.
                   Skip it.
                */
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

    result[k] = '\0';

    printf("After De-stuffing: %s\n", result);

    close(sock);

    return 0;
}
## 2. Receiver Code

#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>

int main()
{
    int server_fd, client_fd;

    char data[200];
    char stuffed[400];

    int i = 0;
    int k = 0;
    int count = 0;

    char flag[] = "01111110";

    struct sockaddr_in server, client;
    socklen_t len = sizeof(client);

    server_fd = socket(AF_INET, SOCK_STREAM, 0);

    server.sin_family = AF_INET;
    server.sin_port = htons(8082);
    server.sin_addr.s_addr = INADDR_ANY;

    bind(server_fd, (struct sockaddr *)&server, sizeof(server));

    listen(server_fd, 5);

    printf("Bit Stuffing Server waiting...\n");

    client_fd = accept(server_fd,
                       (struct sockaddr *)&client,
                       &len);

    int n = recv(client_fd, data, sizeof(data) - 1, 0);
    data[n] = '\0';

    /* Add starting FLAG */
    for (int j = 0; j < 8; j++)
    {
        stuffed[k++] = flag[j];
    }

    /* Bit stuffing */
    while (data[i] != '\0')
    {
        stuffed[k++] = data[i];

        if (data[i] == '1')
        {
            count++;

            if (count == 5)
            {
                stuffed[k++] = '0';
                count = 0;
            }
        }
        else
        {
            count = 0;
        }

        i++;
    }

    /* Add ending FLAG */
    for (int j = 0; j < 8; j++)
    {
        stuffed[k++] = flag[j];
    }

    stuffed[k] = '\0';

    send(client_fd, stuffed, k + 1, 0);

    printf("Bit stuffing completed.\n");
    printf("Stuffed frame: %s\n", stuffed);

    close(client_fd);
    close(server_fd);

    return 0;
}
## 3. Sender Code Explanation

1. **Header Files:** The program includes header files for input/output, string handling, and socket programming. These are required for reading data and communicating between sender and receiver.

2. **Variable Declaration:** `sock` is used to create the socket, and `receiver` stores the receiver's address details. `data` stores the original input bits, while `frame` stores the final stuffed frame. `count` keeps track of consecutive 1s.

3. **Input:** The sender asks the user to enter the data bits using `scanf()`.

4. **Starting Flag:** The frame is initialized with `01111110`. This is the starting flag used to identify the beginning of the frame. Since this flag contains 8 bits, `j` is initialized to 8.

5. **Bit Stuffing:** The program reads each bit of the original data and copies it into the frame. Whenever it finds a `1`, the counter is increased. If five consecutive `1`s are found, an extra `0` is inserted after them, and the counter is reset. If the current bit is `0`, the counter is also reset.

6. **Ending Flag:** After processing all the data bits, `01111110` is added at the end of the frame to mark its completion.

7. **Display:** The program displays the original data and the stuffed frame.

8. **Socket Creation:** The `socket()` function creates a TCP socket. The receiver's IP address is set to `127.0.0.1`, and the port number is set to `9000`.

9. **Connection:** The `connect()` function establishes a connection with the receiver.

10. **Sending Data:** The `send()` function sends the stuffed frame to the receiver.

11. **Closing Socket:** Finally, `close()` closes the socket and the program ends.

## 4. Receiver Code Explanation

1. **Header Files:** The receiver includes the required header files for input/output, string operations, and socket programming.

2. **Variable Declaration:** `sock` is used for the main socket, and `client` handles the accepted connection. `frame` stores the received stuffed frame, while `data` stores the original data after destuffing. `count` tracks consecutive 1s.

3. **Socket Creation:** The `socket()` function creates a TCP socket for communication.

4. **Address Setup:** The receiver uses port number `9000`. `INADDR_ANY` allows it to accept connections through any available network interface.

5. **Bind:** The `bind()` function attaches the socket to the specified port number.

6. **Listen:** The `listen()` function makes the receiver ready to accept incoming connection requests.

7. **Accept:** The `accept()` function accepts the connection request from the sender.

8. **Receiving Frame:** The `recv()` function receives the stuffed frame sent by the sender and stores it in the `frame` array.

9. **Finding Frame Length:** The `strlen()` function calculates the length of the received frame.

10. **Skipping Starting Flag:** The receiver starts reading from index `8` because the first 8 bits belong to the starting flag `01111110`.

11. **Bit Destuffing:** The receiver reads the data bits one by one. Whenever it finds five consecutive `1`s, it skips the next bit because that bit is the extra stuffed `0` added by the sender. The counter is then reset. If a `0` is found, the counter is reset as well.

12. **Removing Ending Flag:** The loop stops before the last 8 bits, so the ending flag `01111110` is not copied into the original data.

13. **Displaying Original Data:** The receiver adds `'\0'` at the end of the recovered data and displays the original data bits.

14. **Closing Sockets:** Finally, `close()` closes both the client socket and the main socket.

---

**Conclusion:** Bit Stuffing is a framing technique used to avoid confusion between data bits and the special flag pattern `01111110`. The sender inserts an extra `0` after every five consecutive `1`s, and the receiver removes this extra `0` to recover the original data.
