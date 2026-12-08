# Practical: Simulation of 1-Bit Sliding Window Protocol

## 1. Sender Code

#include <stdio.h>

int main()
{
    int n;
    int outstanding[100] = {0};
    int acknowledge[100] = {0};
    int transmitted[100] = {0};

    float Tt, Tp;
    float currentTime = 0;
    float timer[100];

    printf("Enter number of frames: ");
    scanf("%d", &n);

    printf("Enter transmission time (Tt): ");
    scanf("%f", &Tt);

    printf("Enter propagation time (Tp): ");
    scanf("%f", &Tp);

    if (n <= 0 || n >= 100 || Tt <= 0 || Tp < 0)
    {
        printf("Invalid input!\n");
        return 1;
    }

    printf("\n--- SENDER SIDE SIMULATION ---\n");

    for (int i = 1; i <= n; i++)
    {
        printf("\nTime: %.2f\n", currentTime);

        transmitted[i] = 1;
        outstanding[i] = 1;

        printf("Frame %d transmitted.\n", i);

        timer[i] = currentTime + Tt + 2 * Tp;

        printf("Timer started for Frame %d.\n", i);
        printf("Timer expiry time: %.2f\n", timer[i]);

        printf("Sender Window: [%d]\n", i);

        printf("\nFrame Status Table:\n");
        printf("Frame\tOutstanding\tAcknowledge\tTransmitted\n");

        for (int j = 1; j <= n; j++)
        {
            printf("%d\t%d\t\t%d\t\t%d\n",
                   j, outstanding[j],
                   acknowledge[j], transmitted[j]);
        }

        currentTime = timer[i];

        acknowledge[i] = 1;
        outstanding[i] = 0;

        printf("\nACK %d received at %.2f\n",
               i, currentTime);

        printf("Timer stopped for Frame %d.\n", i);

        printf("\nUpdated Frame Status Table:\n");
        printf("Frame\tOutstanding\tAcknowledge\tTransmitted\n");

        for (int j = 1; j <= n; j++)
        {
            printf("%d\t%d\t\t%d\t\t%d\n",
                   j, outstanding[j],
                   acknowledge[j], transmitted[j]);
        }

        printf("\nSender window slides forward.\n");
    }

    printf("\nTotal Sender Time: %.2f units\n", currentTime);

    printf("All frames transmitted and acknowledged.\n");

    return 0;
}
```

## 2. Receiver Code


#include <stdio.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <sys/socket.h>

#define PORT 8080

struct Message
{
    int packet_no;
    int seq_no;
    int attempt;
};

int main()
{
    int server_sock, client_sock;
    struct sockaddr_in server, client;
    socklen_t client_len = sizeof(client);

    struct Message msg, ack;
    int expected_seq = 0;

    server_sock = socket(AF_INET, SOCK_STREAM, 0);

    if (server_sock < 0)
    {
        perror("Socket error");
        return 1;
    }

    int option = 1;

    setsockopt(server_sock, SOL_SOCKET, SO_REUSEADDR,
               &option, sizeof(option));

    server.sin_family = AF_INET;
    server.sin_port = htons(PORT);
    server.sin_addr.s_addr = INADDR_ANY;

    if (bind(server_sock, (struct sockaddr *)&server,
             sizeof(server)) < 0)
    {
        perror("Bind error");
        close(server_sock);
        return 1;
    }

    listen(server_sock, 5);

    printf("Receiver waiting...\n");

    client_sock = accept(server_sock,
                         (struct sockaddr *)&client,
                         &client_len);

    if (client_sock < 0)
    {
        perror("Accept error");
        close(server_sock);
        return 1;
    }

    printf("Sender connected.\n\n");

    while (1)
    {
        int received = recv(client_sock, &msg,
                            sizeof(msg), MSG_WAITALL);

        if (received <= 0)
            break;

        printf("----------------------------------\n");

        printf("Receiver: Packet %d received\n",
               msg.packet_no);

        printf("Sequence Number = %d\n", msg.seq_no);

        printf("Transmission Attempt = %d\n",
               msg.attempt);

        if (msg.seq_no == expected_seq)
        {
            printf("Receiver: New packet accepted\n");

            expected_seq = 1 - expected_seq;
        }
        else
        {
            printf("Receiver: Duplicate packet detected\n");
        }

        ack.packet_no = msg.packet_no;
        ack.seq_no = msg.seq_no;
        ack.attempt = msg.attempt;

        printf("Receiver: ACK %d sent\n\n", ack.seq_no);

        if (send(client_sock, &ack, sizeof(ack), 0)
            != sizeof(ack))
        {
            perror("ACK send error");
            break;
        }
    }

    close(client_sock);
    close(server_sock);

    return 0;
}

## 3. Sender Code Explanation

1. **Number of Frames:** The sender takes the total number of frames to be transmitted as input.

2. **Transmission Time (Tt):** It represents the time required to transmit one frame.

3. **Propagation Time (Tp):** It represents the time required for a frame or acknowledgement to travel between sender and receiver.

4. **Outstanding Array:** It keeps track of frames for which acknowledgements have not yet been received. A value of 1 means the frame is outstanding, while 0 means it has been acknowledged.

5. **Transmitted Array:** It records whether a frame has been transmitted. A value of 1 indicates that the frame has been sent.

6. **Acknowledge Array:** It records whether the acknowledgement for a particular frame has been received.

7. **Frame Transmission:** The sender transmits one frame and waits for its acknowledgement before transmitting the next frame.

8. **Timer:** A timer starts after the frame is transmitted. Its expiry time is calculated using Tt and Tp.

9. **Status Table:** After transmission and acknowledgement, the program displays a table containing the values of all three arrays for every frame.

10. **Window Sliding:** After receiving the acknowledgement, the sender moves its window forward to transmit the next frame.

11. **Total Sender Time:** It represents the time required for the sender to transmit all frames and receive their acknowledgements.

## 4. Receiver Code Explanation

1. **Input:** The receiver takes the number of frames, transmission time (Tt), and propagation time (Tp) as input.

2. **Receiver Window:** In the 1-Bit Sliding Window Protocol, the receiver window size is 1 because it accepts one frame at a time.

3. **Frame Reception:** The receiver gets a frame after the transmission time and propagation delay.

4. **Outstanding Array:** It keeps track of frames that are awaiting acknowledgement handling.

5. **Transmitted Array:** It records the frames received through the transmission process.

6. **Acknowledge Array:** It stores the acknowledgement status of each frame. A value of 1 indicates that an acknowledgement has been generated.

7. **Acknowledgement:** After receiving a frame successfully, the receiver sends an acknowledgement to the sender.

8. **Status Table:** The receiver displays a table containing the values of all three arrays at each stage of frame reception.

9. **Window Sliding:** After processing a frame, the receiver moves its window forward to accept the next frame.

10. **Total Receiver Time:** It is calculated using the arrival time of the last frame.

## 5. Sample Input

Use the same input for both programs.

```text
Enter number of frames: 3
Enter transmission time (Tt): 2
Enter propagation time (Tp): 1
```

## 6. Sample Output

### Sender Side

**After transmitting Frame 1:**

| Frame | Outstanding | Acknowledge | Transmitted |
|---|---:|---:|---:|
| 1 | 1 | 0 | 1 |
| 2 | 0 | 0 | 0 |
| 3 | 0 | 0 | 0 |

**After receiving ACK 1:**

| Frame | Outstanding | Acknowledge | Transmitted |
|---|---:|---:|---:|
| 1 | 0 | 1 | 1 |
| 2 | 0 | 0 | 0 |
| 3 | 0 | 0 | 0 |

**After transmitting Frame 2:**

| Frame | Outstanding | Acknowledge | Transmitted |
|---|---:|---:|---:|
| 1 | 0 | 1 | 1 |
| 2 | 1 | 0 | 1 |
| 3 | 0 | 0 | 0 |

**After receiving ACK 2:**

| Frame | Outstanding | Acknowledge | Transmitted |
|---|---:|---:|---:|
| 1 | 0 | 1 | 1 |
| 2 | 0 | 1 | 1 |
| 3 | 0 | 0 | 0 |

**After transmitting Frame 3:**

| Frame | Outstanding | Acknowledge | Transmitted |
|---|---:|---:|---:|
| 1 | 0 | 1 | 1 |
| 2 | 0 | 1 | 1 |
| 3 | 1 | 0 | 1 |

**After receiving ACK 3:**

| Frame | Outstanding | Acknowledge | Transmitted |
|---|---:|---:|---:|
| 1 | 0 | 1 | 1 |
| 2 | 0 | 1 | 1 |
| 3 | 0 | 1 | 1 |

Total Sender Time = **12 units**

### Receiver Side

**After receiving Frame 1:**

| Frame | Outstanding | Acknowledge | Transmitted |
|---|---:|---:|---:|
| 1 | 0 | 1 | 1 |
| 2 | 0 | 0 | 0 |
| 3 | 0 | 0 | 0 |

**After receiving Frame 2:**

| Frame | Outstanding | Acknowledge | Transmitted |
|---|---:|---:|---:|
| 1 | 0 | 1 | 1 |
| 2 | 0 | 1 | 1 |
| 3 | 0 | 0 | 0 |

**After receiving Frame 3:**

| Frame | Outstanding | Acknowledge | Transmitted |
|---|---:|---:|---:|
| 1 | 0 | 1 | 1 |
| 2 | 0 | 1 | 1 |
| 3 | 0 | 1 | 1 |

Total Receiver Time = **11 units**

## 7. Conclusion

The 1-Bit Sliding Window Protocol is a Stop-and-Wait protocol that uses a 1-bit sequence number, alternating between 0 and 1. It allows only one frame to remain unacknowledged at a time. The sender waits for an acknowledgement before transmitting the next frame, ensuring reliable and sequential communication.
