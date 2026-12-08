# Practical: Direct Sequence Spread Spectrum (DSSS)

## 1. Sender Code

#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <sys/socket.h>

#define PORT 8081
#define MAX_BITS 100

int main()
{
    int sock;
    struct sockaddr_in server;

    char data[MAX_BITS];
    char spread[MAX_BITS * 11 + 1];

    int barker[11] = {1,0,1,1,0,1,1,1,0,0,0};

    int i, j;
    int bitCount;
    int k = 0;

    sock = socket(AF_INET, SOCK_STREAM, 0);

    if (sock < 0)
    {
        perror("Socket creation failed");
        return 1;
    }

    printf("Socket created successfully\n");

    memset(&server, 0, sizeof(server));

    server.sin_family = AF_INET;
    server.sin_port = htons(PORT);
    server.sin_addr.s_addr = inet_addr("127.0.0.1");

    if (connect(sock, (struct sockaddr *)&server,
                sizeof(server)) < 0)
    {
        perror("Connection failed");
        close(sock);
        return 1;
    }

    printf("Connected to server\n");

    printf("Enter binary data: ");
    scanf("%99s", data);

    bitCount = strlen(data);

    for (i = 0; i < bitCount; i++)
    {
        int bit = data[i] - '0';

        for (j = 0; j < 11; j++)
        {
            spread[k++] = (bit ^ barker[j]) + '0';
        }
    }

    spread[k] = '\0';

    printf("\nOriginal Data : %s\n", data);

    printf("Spread Data   : ");

    for (i = 0; i < k; i++)
    {
        printf("%c", spread[i]);

        if ((i + 1) % 11 == 0)
            printf(" ");
    }

    printf("\n");

    /* Send */
    if (send(sock, spread, k + 1, 0) < 0)
    {
        perror("Send failed");
        close(sock);
        return 1;
    }

    printf("Spread data sent to server\n");

    close(sock);

    return 0;
}

## 2. Receiver Code

#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <sys/socket.h>

#define PORT 8081
#define MAX_CHIPS 1101

int main()
{
    int server_fd, client_fd;
    struct sockaddr_in server, client;
    socklen_t client_len = sizeof(client);

    char spread[MAX_CHIPS];
    char recovered[MAX_CHIPS / 11 + 1];

    int barker[11] = {1,0,1,1,0,1,1,1,0,0,0};

    int i, j;
    int bitCount = 0;


    server_fd = socket(AF_INET, SOCK_STREAM, 0);

    if (server_fd < 0)
    {
        perror("Socket creation failed");
        return 1;
    }

    printf("Socket created successfully\n");

    int opt = 1;
    setsockopt(server_fd, SOL_SOCKET, SO_REUSEADDR,
               &opt, sizeof(opt));


    memset(&server, 0, sizeof(server));

    server.sin_family = AF_INET;
    server.sin_port = htons(PORT);
    server.sin_addr.s_addr = INADDR_ANY;


    if (bind(server_fd, (struct sockaddr *)&server,
             sizeof(server)) < 0)
    {
        perror("Bind failed");
        close(server_fd);
        return 1;
    }

    printf("Bind successful\n");

    /* Listen */
    if (listen(server_fd, 5) < 0)
    {
        perror("Listen failed");
        close(server_fd);
        return 1;
    }

    printf("Waiting for client...\n");

    /* Accept client */
    client_fd = accept(server_fd,
                       (struct sockaddr *)&client,
                       &client_len);

    if (client_fd < 0)
    {
        perror("Accept failed");
        close(server_fd);
        return 1;
    }

    printf("Client connected\n");

 
    memset(spread, 0, sizeof(spread));

    int received = recv(client_fd, spread,
                        sizeof(spread) - 1, 0);

    if (received <= 0)
    {
        perror("Receive failed");
        close(client_fd);
        close(server_fd);
        return 1;
    }

    spread[received] = '\0';

    printf("\nReceived Spread Data: ");

    for (i = 0; i < received; i++)
    {
        printf("%c", spread[i]);

        if ((i + 1) % 11 == 0)
            printf(" ");
    }

    printf("\n");


    for (i = 0; i + 10 < received; i += 11)
    {
        int result = 0;

        for (j = 0; j < 11; j++)
        {
            int chip = spread[i + j] - '0';
            result += chip ^ barker[j];
        }

        if (result == 11)
            recovered[bitCount++] = '1';
        else
            recovered[bitCount++] = '0';
    }

    recovered[bitCount] = '\0';

    printf("Recovered Data: %s\n", recovered);

    close(client_fd);
    close(server_fd);

    return 0;
}
## 3. Sender Code Explanation

1. **Header Files:** The program includes standard libraries for input/output, memory allocation, string operations, and socket communication.

2. **Data and Chip Sequence:**
   - `data[]` stores the original binary data entered by the user.
   - `chip[]` stores the fixed 11-bit chip sequence: `10110111000`.

3. **Length Calculation:**
   - `data_len` stores the number of original data bits.
   - `chip_len` stores the number of bits in the chip sequence.
   - `spread_len` calculates the total spread signal length by multiplying `data_len` and `chip_len`.

4. **Memory Allocation:** `calloc()` dynamically allocates memory for the spread signal.

5. **DSSS Spreading:**
   - The outer loop selects each original data bit.
   - The inner loop compares it with every bit of the chip sequence.
   - If both bits are equal, it stores `0`; otherwise, it stores `1`.
   - This performs XOR operation without using the `^` operator.

6. **Socket Creation:** `socket()` creates a TCP socket for communication.

7. **Server Setup:**
   - `bind()` assigns port number 9001 to the server.
   - `listen()` waits for incoming connections.
   - `accept()` accepts the receiver's connection.

8. **Sending Data:** The sender first transmits the length of the spread signal using `send()`, followed by the actual spread signal.

9. **Memory Cleanup:** `close()` closes the sockets, and `free()` releases the dynamically allocated memory.

## 4. Receiver Code Explanation

1. **Header Files:** The receiver includes libraries for input/output, memory allocation, string handling, and socket communication.

2. **Chip Sequence:** The receiver uses the same fixed 11-bit chip sequence `10110111000` that was used by the sender.

3. **Socket Connection:**
   - `socket()` creates a TCP client socket.
   - `server_addr` stores the server address and port number 9001.
   - `connect()` establishes a connection with the sender.

4. **Receiving Spread Signal:** The receiver first uses `recv()` to receive the spread signal length and then receives the actual spread signal.

5. **Memory Allocation:** `calloc()` allocates memory for storing the received spread signal and the recovered original data.

6. **Data Length Calculation:** The original data length is calculated by dividing `spread_len` by `chip_len`.

7. **DSSS Despreading:**
   - The outer loop processes the spread signal in groups of 11 bits.
   - The inner loop compares each group with the original chip sequence.
   - It counts the number of positions where the bits are different.
   - If all 11 bits are different, the recovered original bit is `1`.
   - Otherwise, the recovered original bit is `0`.

8. **Displaying Output:** The receiver displays the received spread signal, chip sequence, and recovered original data.

9. **Memory Cleanup:** `close()` closes the client socket, while `free()` releases the allocated memory.

## 5. Conclusion

The Direct Sequence Spread Spectrum (DSSS) technique was successfully implemented using TCP socket programming. The sender spreads the original binary data using a fixed chip sequence, and the receiver performs despreading using the same chip sequence to recover the original data.
