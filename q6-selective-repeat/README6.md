# Practical: Simulation of Selective Repeat Sliding Window Protocol in Peer-to-Peer Mode

## 1. Sender Code


#include <stdio.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <string.h>

#define PORT 8080
#define MAX 100

// Information sent for every packet
struct Message
{
    int packet;
    int lost;
    int retransmission;
    float sent_time;
};

int main()
{
    int sock;
    int packets, window, lost_packet;
    int i, j, ack;
    int total_transmissions = 0;
    
    int acknowledged[MAX] = {0};

    float TT, TP;
    float current_time = 0.0;
    float timeout;

    float sent_time[MAX];
    float timer_expiry[MAX];

    struct Message msg;
    struct sockaddr_in server;

    sock = socket(AF_INET, SOCK_STREAM, 0);

    server.sin_family = AF_INET;
    server.sin_port = htons(PORT);
    server.sin_addr.s_addr = inet_addr("127.0.0.1");

    if (connect(sock, (struct sockaddr *)&server, sizeof(server)) < 0)
    {
        printf("Connection failed.\n");
        return 1;
    }

    printf("Connected to server.\n");

    printf("Enter Transmission Time (TT): ");
    scanf("%f", &TT);

    printf("Enter Propagation Time (TP): ");
    scanf("%f", &TP);

    printf("Enter total packets (max 99): ");
    scanf("%d", &packets);

    printf("Enter window size: ");
    scanf("%d", &window);

    printf("Enter packet number to simulate loss (0 for no loss): ");
    scanf("%d", &lost_packet);

    if (packets < 1 || packets >= MAX ||
        window < 1 || window > packets ||
        lost_packet < 0 || lost_packet > packets ||
        TT <= 0 || TP < 0)
    {
        printf("Invalid input.\n");
        close(sock);
        return 1;
    }

    // Timeout includes a small safety margin of TT
    timeout = 3 * TT + 2 * TP;

    send(sock, &window, sizeof(window), 0);
    send(sock, &TT, sizeof(TT), 0);
    send(sock, &TP, sizeof(TP), 0);

    printf("\nSELECTIVE REPEAT SLIDING WINDOW PROTOCOL\n");
    printf("TT = %.2f, TP = %.2f\n", TT, TP);
    printf("Window Size = %d\n", window);
    printf("Timeout = %.2f\n", timeout);

    // Process packets window by window
    for (i = 1; i <= packets; i += window)
    {
        int start = i;
        int end = i + window - 1;

        float window_start = current_time;
        float receiver_start;
        float receiver_end = 0.0;
        float sender_end = current_time;

        int lost_in_window = 0;

        if (end > packets)
            end = packets;

        printf("\n==================================\n");
        printf("SENDER WINDOW: %d to %d\n", start, end);
        printf("==================================\n");

        // Send all packets in the current window
        for (j = start; j <= end; j++)
        {
            sent_time[j] = window_start + (j - start) * TT;
            timer_expiry[j] = sent_time[j] + timeout;

            msg.packet = j;
            msg.lost = (j == lost_packet);
            msg.retransmission = 0;
            msg.sent_time = sent_time[j];

            printf("\nPacket %d sent at: %.2f\n",
                   j, sent_time[j]);

            printf("Timer started at: %.2f\n",
                   sent_time[j]);

            printf("Timer expires at: %.2f\n",
                   timer_expiry[j]);

            send(sock, &msg, sizeof(msg), 0);

            total_transmissions++;
        }

        // Receive individual ACKs
        for (j = start; j <= end; j++)
        {
            recv(sock, &ack, sizeof(ack), 0);

            float packet_received = sent_time[j] + TT + TP;
            float ack_sent = packet_received + TT;
            float ack_received = ack_sent + TP;

            if (j == start)
                receiver_start = packet_received;

            if (ack == j)
            {
                acknowledged[j] = 1;

                printf("\nACK %d sent at: %.2f\n",
                       ack, ack_sent);

                printf("ACK %d received at: %.2f\n",
                       ack, ack_received);

                printf("Timer for Packet %d stopped.\n", j);

                if (ack_received > sender_end)
                    sender_end = ack_received;

                if (ack_sent > receiver_end)
                    receiver_end = ack_sent;
            }
            else
            {
                printf("\nPacket %d not acknowledged.\n", j);

                printf("Timer for Packet %d expires at: %.2f\n",
                       j, timer_expiry[j]);

                lost_in_window = j;
            }
        }

        // Selective Repeat: retransmit only the lost packet
        if (lost_in_window != 0)
        {
            j = lost_in_window;

            printf("\nSELECTIVE REPEAT RETRANSMISSION\n");

            printf("Timer expired for Packet %d at: %.2f\n",
                   j, timer_expiry[j]);

            msg.packet = j;
            msg.lost = 0;
            msg.retransmission = 1;
            msg.sent_time = timer_expiry[j];

            printf("\nOnly Packet %d retransmitted at: %.2f\n",
                   j, msg.sent_time);

            send(sock, &msg, sizeof(msg), 0);

            total_transmissions++;

            recv(sock, &ack, sizeof(ack), 0);

            if (ack == j)
            {
                acknowledged[j] = 1;

                float packet_received = msg.sent_time + TT + TP;
                float ack_sent = packet_received + TT;
                float ack_received = ack_sent + TP;

                printf("ACK %d sent at: %.2f\n",
                       ack, ack_sent);

                printf("ACK %d received at: %.2f\n",
                       ack, ack_received);

                printf("Timer for Packet %d stopped.\n", j);

                if (ack_received > sender_end)
                    sender_end = ack_received;

                if (ack_sent > receiver_end)
                    receiver_end = ack_sent;
            }
        }

        // Display window completion times
        current_time = sender_end;

        printf("\nSender Window %d to %d completed at: %.2f\n",
               start, end, sender_end);

        printf("Sender Window Total Time: %.2f\n",
               sender_end - window_start);

        printf("Receiver Window %d to %d completed at: %.2f\n",
               start, end, receiver_end);

        printf("Receiver Window Total Time: %.2f\n",
               receiver_end - receiver_start);
    }

    // Tell receiver that transmission is complete
    msg.packet = -1;
    send(sock, &msg, sizeof(msg), 0);

    printf("\n==================================\n");
    printf("TOTAL TRANSMISSIONS = %d\n", total_transmissions);
    printf("TOTAL TIME = %.2f\n", current_time);
    printf("All packets acknowledged successfully.\n");
    printf("==================================\n");

    close(sock);

    return 0;
}

## 2. Receiver Code


#include <stdio.h>
#include <unistd.h>
#include <arpa/inet.h>

#define PORT 8080
#define MAX 100

struct Message
{
    int packet;
    int lost;
    int retransmission;
    float sent_time;
};

int main()
{
    int server_fd, client_fd;
    int packet, window, ack;
    int expected = 1;
    int received[MAX] = {0};

    float TT, TP;

    struct Message msg;

    struct sockaddr_in server, client;
    socklen_t len = sizeof(client);

    server_fd = socket(AF_INET, SOCK_STREAM, 0);

    server.sin_family = AF_INET;
    server.sin_port = htons(PORT);
    server.sin_addr.s_addr = INADDR_ANY;

    bind(server_fd,
         (struct sockaddr *)&server,
         sizeof(server));

    listen(server_fd, 1);

    printf("Server waiting for connection...\n");

    client_fd = accept(server_fd,
                       (struct sockaddr *)&client,
                       &len);

    printf("Client connected.\n");

    recv(client_fd, &window, sizeof(window), 0);
    recv(client_fd, &TT, sizeof(TT), 0);
    recv(client_fd, &TP, sizeof(TP), 0);

    printf("Window Size = %d\n", window);
    printf("TT = %.2f, TP = %.2f\n", TT, TP);

    while (1)
    {
        recv(client_fd, &msg, sizeof(msg), 0);

        packet = msg.packet;

        if (packet == -1)
            break;

        float packet_received = msg.sent_time + TT + TP;

        printf("\n----------------------------------\n");

        if (msg.retransmission)
            printf("Receiver: Retransmitted Packet %d received\n", packet);
        else
            printf("Receiver: Packet %d received\n", packet);

        printf("Packet %d arrived at: %.2f\n",
               packet, packet_received);

        if (msg.lost == 1)
        {
            printf("Receiver: Packet %d was LOST\n", packet);

            // -1 indicates no ACK for the simulated lost packet
            ack = -1;
        }
        else if (packet < expected)
        {
            // Duplicate packet: send its ACK again
            ack = packet;

            printf("Receiver: Duplicate Packet %d received\n", packet);
            printf("Receiver: ACK %d sent\n", ack);
        }
        else if (packet >= expected &&
                 packet < expected + window)
        {
            // Accept and buffer packet, even if out of order
            received[packet] = 1;

            ack = packet;

            if (packet == expected)
                printf("Receiver: Packet %d accepted in order\n", packet);
            else
                printf("Receiver: Packet %d buffered\n", packet);

            printf("Receiver: ACK %d sent\n", ack);

            // Deliver buffered packets in order
            while (received[expected] == 1)
            {
                printf("Receiver: Packet %d delivered\n", expected);
                expected++;
            }
        }
        else
        {
            // Packet is outside the receiver window
            ack = -1;

            printf("Receiver: Packet outside window. Not accepted.\n");
        }

        send(client_fd, &ack, sizeof(ack), 0);
    }

    printf("\nAll packets received and delivered in order.\n");

    close(client_fd);
    close(server_fd);

    return 0;
}

## 3. Sender Code Explanation

1. **Number of Frames:** The sender takes the total number of frames to be transmitted as input.

2. **Window Size:** It specifies the maximum number of frames that can be transmitted without waiting for acknowledgements.

3. **Transmission Time (Tt):** It is the time required to transmit one frame.

4. **Propagation Time (Tp):** It is the time required for a frame or acknowledgement to travel between sender and receiver.

5. **Frame Transmission:** The sender can transmit multiple frames within its window without waiting for individual acknowledgements.

6. **Individual Timers:** In Selective Repeat, each transmitted frame has its own timer. The timer is started when the frame is transmitted.

7. **Acknowledgement:** Each frame is acknowledged separately by the receiver.

8. **Timer Management:** When an acknowledgement arrives, only the timer of that particular frame is stopped.

9. **Window Sliding:** The sender moves its window forward when acknowledgements for the earliest outstanding frames are received.

10. **Total Sender Time:** It is calculated using the arrival time of the acknowledgement for the last frame.

## 4. Receiver Code Explanation

1. **Input:** The receiver takes the number of frames, window size, transmission time (Tt), and propagation time (Tp) as input.

2. **Frame Reception:** The receiver gets frames after the transmission time and propagation delay.

3. **Receiver Window:** Unlike Go-Back-N, Selective Repeat allows the receiver to accept and buffer out-of-order frames within its window.

4. **Frame Storage:** The `received[]` array keeps track of which frames have been successfully received.

5. **Acknowledgement:** The receiver sends a separate acknowledgement for every correctly received frame.

6. **Out-of-Order Frames:** If a frame arrives out of order but is within the receiver window, it is stored instead of being discarded.

7. **Window Sliding:** The receiver moves its window forward when all the earliest consecutive frames have been received.

8. **Total Receiver Time:** It is calculated using the arrival time of the last frame.

**Conclusion:** Selective Repeat is a sliding window protocol in which the sender maintains an individual timer for every transmitted frame. The receiver can accept and store out-of-order frames and acknowledge each frame separately. If a frame is lost, only that particular frame needs to be retransmitted.
