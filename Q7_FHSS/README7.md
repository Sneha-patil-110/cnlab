# Frequency Hopping Spread Spectrum (FHSS)

## 1. Sender Code

```c
#include<stdio.h>
#include<stdlib.h>
#include<string.h>
#include<unistd.h>
#include<sys/socket.h>
#include<netinet/in.h>

int main()
{
    int server_socket, client_socket;
    struct sockaddr_in server_addr;
    socklen_t len;

    char data[] = "HELLOWORLD";
    int hop[] = {2,0,3,1};      // Hopping sequence
    char msg[50];

    server_socket = socket(AF_INET, SOCK_STREAM, 0);

    server_addr.sin_family = AF_INET;
    server_addr.sin_port = htons(9000);
    server_addr.sin_addr.s_addr = INADDR_ANY;

    bind(server_socket,
         (struct sockaddr*)&server_addr,
         sizeof(server_addr));

    listen(server_socket,5);

    len = sizeof(server_addr);

    client_socket = accept(server_socket,
                          (struct sockaddr*)&server_addr,
                          &len);

    printf("Sender:\n\n");

    for(int i=0;i<strlen(data);i++)
    {
        sprintf(msg,"Freq F%d -> %c",
                hop[i%4],
                data[i]);

        printf("%s\n",msg);

        send(client_socket,
             msg,
             sizeof(msg),
             0);

        sleep(1);
    }

    close(client_socket);
    close(server_socket);

    return 0;
}
```

## 2. Receiver Code

```c
#include<stdio.h>
#include<stdlib.h>
#include<string.h>
#include<unistd.h>
#include<sys/socket.h>
#include<netinet/in.h>
#include<arpa/inet.h>

int main()
{
    int client_socket;
    struct sockaddr_in server_addr;

    char msg[50];
    int hop[]={2,0,3,1};

    client_socket = socket(AF_INET,SOCK_STREAM,0);

    server_addr.sin_family=AF_INET;
    server_addr.sin_port=htons(9000);
    server_addr.sin_addr.s_addr=inet_addr("127.0.0.1");

    connect(client_socket,
            (struct sockaddr*)&server_addr,
            sizeof(server_addr));

    printf("Receiver:\n\n");

    for(int i=0;i<10;i++)
    {
        recv(client_socket,msg,sizeof(msg),0);

        printf("Listening on F%d : %s\n",
                hop[i%4],
                msg);
    }

    close(client_socket);

    return 0;
}
```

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