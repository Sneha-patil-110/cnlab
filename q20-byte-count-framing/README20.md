# Byte Count Framing

## 1. Sender Code
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>

int main()
{
    int sock;
    char data[100];
    char frame[105];

    int count;
    int k = 0;

    struct sockaddr_in server;

    sock = socket(AF_INET, SOCK_STREAM, 0);

    server.sin_family = AF_INET;
    server.sin_port = htons(8080);
    server.sin_addr.s_addr = inet_addr("127.0.0.1");

    connect(sock, (struct sockaddr *)&server, sizeof(server));

    printf("Enter data: ");
    scanf("%s", data);

    /* Calculate total frame size */
    count = strlen(data) + 1;   // +1 for count byte

    /* Add count at beginning */
    frame[k++] = count;

    /* Add data */
    for (int i = 0; data[i] != '\0'; i++)
    {
        frame[k++] = data[i];
    }

    send(sock, frame, k, 0);

    printf("Frame sent with Byte Count: %d\n", count);

    close(sock);

    return 0;
}

## 2. Receiver Code

#include <stdio.h>
#include <unistd.h>
#include <arpa/inet.h>

int main()
{
    int server_fd, client_fd;

    char frame[100];
    char data[100];

    int count;
    int i;

    struct sockaddr_in server, client;
    socklen_t len = sizeof(client);

    server_fd = socket(AF_INET, SOCK_STREAM, 0);

    server.sin_family = AF_INET;
    server.sin_port = htons(8080);
    server.sin_addr.s_addr = INADDR_ANY;

    bind(server_fd, (struct sockaddr *)&server, sizeof(server));

    listen(server_fd, 5);

    printf("Receiver waiting...\n");

    client_fd = accept(server_fd,
                       (struct sockaddr *)&client,
                       &len);

    recv(client_fd, frame, sizeof(frame), 0);

    /* Read byte count */
    count = frame[0];

    printf("Byte Count: %d\n", count);

    /* Read data according to count */
    for (i = 1; i < count; i++)
    {
        data[i - 1] = frame[i];
    }

    data[i - 1] = '\0';

    printf("Received Data: %s\n", data);

    close(client_fd);
    close(server_fd);

    return 0;
}

## 3. Sender Code Explanation

1. **Header Files:** The program includes header files for input/output, string operations, and socket programming. These are required for handling data and communicating between sender and receiver.

2. **Variable Declaration:** `sock` is used to create the socket, and `receiver` stores the receiver's address details. `data` stores the input frames, while `frame` stores the final byte-count frame. `count` temporarily stores the length of each frame.

3. **Input:** The sender asks the user to enter the number of frames. Then, it reads the data for each frame using a `for` loop.

4. **Creating Byte-Count Frame:** The program uses `strlen()` to find the length of each frame. The `sprintf()` function converts this length into a string and stores it in `count`. Then, `strcat()` adds the count followed by the actual data to the final frame.

5. **Displaying Frame:** The program displays the complete transmitted frame containing the count and data of all frames.

6. **Socket Creation:** The `socket()` function creates a TCP socket. The receiver's IP address is set to `127.0.0.1`, and the port number is set to `9000`.

7. **Connection:** The `connect()` function establishes a connection with the receiver.

8. **Sending Data:** The `send()` function sends the framed data to the receiver.

9. **Closing Socket:** Finally, `close()` closes the socket and the program ends.

## 4. Receiver Code Explanation

1. **Header Files:** The receiver includes the required header files for input/output, string handling, and socket programming.

2. **Variable Declaration:** `sock` is used for the main socket, and `client` handles the accepted connection. `frame` stores the received framed data, while `data` stores the original data after decoding. `len` stores the length of each frame.

3. **Socket Creation:** The `socket()` function creates a TCP socket for communication.

4. **Address Setup:** The receiver uses port number `9000`. `INADDR_ANY` allows it to accept connections through any available network interface.

5. **Bind:** The `bind()` function attaches the socket to the specified port number.

6. **Listen:** The `listen()` function makes the receiver ready to accept incoming connections.

7. **Accept:** The `accept()` function accepts the connection request from the sender.

8. **Receiving Data:** The `recv()` function receives the framed data sent by the sender and stores it in the `frame` array.

9. **Byte-Count Decoding:** The receiver reads the count value from the frame. It subtracts `'0'` to convert the count character into an integer. This value tells the receiver how many data characters belong to that frame.

10. **Extracting Data:** Using a `for` loop, the receiver copies the specified number of characters from the received frame into the `data` array. It then moves to the next count and repeats the process until all frames are decoded.

11. **Displaying Original Data:** After decoding all the frames, the receiver displays the recovered original data.

12. **Closing Sockets:** Finally, `close()` closes both the client socket and the main socket.

---

**Conclusion:** Byte Count Framing is a framing technique in which the length of each frame is added before its data. The receiver reads the count to identify how many characters belong to each frame and uses it to recover the original data.
