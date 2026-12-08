# Practical: Simulation of Go-Back-N Sliding Window Protocol

## 1. Sender Code


#include <stdio.h>
#include <unistd.h>
#include <arpa/inet.h>

#define PORT 8080

int main()
{
    int sock;
    int packets, window, lost_packet;
    int packet, ack;
    int i, j, first_lost;
    int total_transmissions = 0;

    float TT, TP, current_time = 0.0;
    float sent_time[101], ack_sent, ack_received;
    float last_ack_time, timer_start, timer_expiry;
    float timeout;

    struct sockaddr_in server;

    sock = socket(AF_INET, SOCK_STREAM, 0);

    server.sin_family = AF_INET;
    server.sin_port = htons(PORT);
    server.sin_addr.s_addr = inet_addr("127.0.0.1");

    connect(sock, (struct sockaddr *)&server, sizeof(server));

    printf("Connected to server.\n");

    printf("Enter Transmission Time (TT): ");
    scanf("%f", &TT);

    printf("Enter Propagation Time (TP): ");
    scanf("%f", &TP);

    printf("Enter total packets: ");
    scanf("%d", &packets);

    printf("Enter window size: ");
    scanf("%d", &window);

    printf("Enter packet number to simulate loss (0 for no loss): ");
    scanf("%d", &lost_packet);

    if (TT <= 0 || TP < 0 || packets <= 0 ||
        packets > 100 || window <= 0 || window > packets ||
        lost_packet < 0 || lost_packet > packets)
    {
        printf("Invalid input!\n");
        close(sock);
        return 1;
    }

    send(sock, &window, sizeof(window), 0);

    // Simplified retransmission timeout.
    // It is longer than the expected ACK round-trip time.
    timeout = 2 * TP + 2 * TT + TT;

    printf("\nGO-BACK-N SLIDING WINDOW PROTOCOL\n");
    printf("TT = %.2f\n", TT);
    printf("TP = %.2f\n", TP);
    printf("Window Size = %d\n", window);
    printf("Timeout = %.2f\n", timeout);

    for (i = 1; i <= packets; i += window)
    {
        int start = i;
        int end = i + window - 1;

        if (end > packets)
            end = packets;

        first_lost = 0;
        last_ack_time = current_time;

        printf("\n================================\n");
        printf("Sender Window: %d to %d\n", start, end);
        printf("================================\n");

        // Transmit the complete window.
        for (j = start; j <= end; j++)
        {
            int is_lost = (j == lost_packet);

            packet = j;
            sent_time[j] = current_time;

            printf("\nPacket %d sent at: %.2f\n",
                   packet, sent_time[j]);

            printf("Packet %d expected to arrive at: %.2f\n",
                   packet, sent_time[j] + TT + TP);

            send(sock, &packet, sizeof(packet), 0);
            send(sock, &is_lost, sizeof(is_lost), 0);

            total_transmissions++;
            current_time += TT;
        }

        // Receive one status response for each transmitted packet.
        for (j = start; j <= end; j++)
        {
            recv(sock, &ack, sizeof(ack), 0);

            if (ack == -1)
            {
                printf("\nPacket %d LOST. No ACK received.\n", j);

                if (first_lost == 0)
                    first_lost = j;
            }
            else
            {
                ack_sent = sent_time[j] + 2 * TT + TP;
                ack_received = ack_sent + TP;

                if (ack == j)
                {
                    printf("\nACK %d sent at: %.2f\n",
                           ack, ack_sent);

                    printf("ACK %d received at: %.2f\n",
                           ack, ack_received);
                }
                else
                {
                    printf("\nPacket %d not acknowledged.\n", j);

                    printf("Duplicate ACK %d sent at: %.2f\n",
                           ack, ack_sent);

                    printf("Duplicate ACK %d received at: %.2f\n",
                           ack, ack_received);

                    if (first_lost == 0)
                        first_lost = j;
                }

                if (ack_received > last_ack_time)
                    last_ack_time = ack_received;
            }
        }

        if (first_lost != 0)
        {
            // Timer starts after transmission of oldest
            // unacknowledged packet is complete.
            timer_start = sent_time[first_lost] + TT;
            timer_expiry = timer_start + timeout;

            printf("\nTimer started for Packet %d at: %.2f\n",
                   first_lost, timer_start);

            printf("Timer expires at: %.2f\n", timer_expiry);

            // Wait until timeout. Duplicate ACKs do not
            // acknowledge the missing packet.
            current_time = timer_expiry;

            printf("\nTimer expired at: %.2f\n", current_time);

            printf("\nGO-BACK-N RETRANSMISSION\n");

            // Retransmit the lost packet and all following
            // unacknowledged packets in this window.
            for (j = first_lost; j <= end; j++)
            {
                int no_error = 0;

                packet = j;
                sent_time[j] = current_time;

                printf("\nPacket %d retransmitted at: %.2f\n",
                       packet, sent_time[j]);

                printf("Packet %d expected to arrive at: %.2f\n",
                       packet, sent_time[j] + TT + TP);

                send(sock, &packet, sizeof(packet), 0);
                send(sock, &no_error, sizeof(no_error), 0);

                total_transmissions++;
                current_time += TT;
            }

            // Receive ACKs for retransmitted packets.
            for (j = first_lost; j <= end; j++)
            {
                recv(sock, &ack, sizeof(ack), 0);

                ack_sent = sent_time[j] + 2 * TT + TP;
                ack_received = ack_sent + TP;

                printf("\nACK %d sent at: %.2f\n",
                       ack, ack_sent);

                printf("ACK %d received at: %.2f\n",
                       ack, ack_received);
            }

            current_time = ack_received;
        }
        else
        {
            current_time = last_ack_time;
        }

        printf("\nWindow %d to %d completed.\n", start, end);
    }

    packet = -1;
    send(sock, &packet, sizeof(packet), 0);

    printf("\n================================\n");
    printf("Total Transmissions = %d\n", total_transmissions);
    printf("Total Retransmissions = %d\n",
           total_transmissions - packets);
    printf("Total Time = %.2f\n", current_time);
    printf("All packets transmitted successfully.\n");

    close(sock);

    return 0;
}

## 2. Receiver Code

#include <stdio.h>
#include <unistd.h>
#include <arpa/inet.h>

#define PORT 8080

int main()
{
    int server_fd, client_fd;
    int packet, window, lost;
    int ack;
    int expected = 1;

    struct sockaddr_in server, client;
    socklen_t len = sizeof(client);

    server_fd = socket(AF_INET, SOCK_STREAM, 0);

    server.sin_family = AF_INET;
    server.sin_port = htons(PORT);
    server.sin_addr.s_addr = INADDR_ANY;

    bind(server_fd, (struct sockaddr *)&server, sizeof(server));

    listen(server_fd, 1);

    printf("Server waiting for connection...\n");

    client_fd = accept(server_fd,
                       (struct sockaddr *)&client,
                       &len);

    printf("Client connected.\n");

    recv(client_fd, &window, sizeof(window), 0);

    printf("Window Size = %d\n", window);

    while (1)
    {
        recv(client_fd, &packet, sizeof(packet), 0);

        if (packet == -1)
            break;

        recv(client_fd, &lost, sizeof(lost), 0);

        if (lost == 1)
        {
            printf("\nReceiver: Packet %d LOST\n", packet);

            // No ACK is generated for a lost packet.
            ack = -1;
        }
        else if (packet == expected)
        {
            printf("\nReceiver: Packet %d received\n", packet);
            printf("Receiver: Packet %d accepted\n", packet);

            ack = packet;
            expected++;

            printf("Receiver: ACK %d sent\n", ack);
        }
        else
        {
            printf("\nReceiver: Packet %d received out of order\n",
                   packet);

            printf("Receiver: Packet %d discarded\n", packet);

            // Cumulative ACK for the last correctly received packet.
            ack = expected - 1;

            printf("Receiver: Duplicate ACK %d sent\n", ack);
        }

        send(client_fd, &ack, sizeof(ack), 0);
    }

    printf("\nAll packets received successfully.\n");

    close(client_fd);
    close(server_fd);

    return 0;
}

## 3. Sender Code Explanation

1. **Number of Frames:** The sender takes the total number of frames to be transmitted as input.

2. **Window Size:** It specifies the maximum number of frames that can be sent without waiting for acknowledgements.

3. **Transmission Time (Tt):** It is the time required to transmit one frame.

4. **Propagation Time (Tp):** It is the time required for a frame or acknowledgement to travel between sender and receiver.

5. **Frame Transmission:** The sender transmits frames one after another as long as space is available in its window.

6. **Timer:** A timer is started for the oldest unacknowledged frame. Its expiry time is calculated using transmission and propagation times.

7. **Acknowledgement:** When the sender receives an acknowledgement, it stops the timer for that frame.

8. **Window Sliding:** After receiving an acknowledgement, the sender moves its window forward and transmits additional frames.

9. **Total Sender Time:** It is calculated using the arrival time of the acknowledgement for the last frame.

## 4. Receiver Code Explanation

1. **Input:** The receiver takes the number of frames, sender window size, transmission time (Tt), and propagation time (Tp) as input.

2. **Transmission Schedule:** It calculates the time at which each frame is transmitted by the sender so that it can simulate frame arrivals.

3. **Frame Reception:** The receiver gets frames after the transmission time and propagation delay.

4. **Receiver Window:** In Go-Back-N, the receiver window size is always 1 because it accepts only the next expected frame.

5. **Acknowledgement:** After successfully receiving a frame, the receiver sends an acknowledgement (ACK) to the sender.

6. **Sequential Reception:** Frames are accepted in the correct order. Out-of-order frames would be discarded in an actual Go-Back-N implementation.

7. **Total Receiver Time:** It is calculated using the arrival time of the last frame.

8. **Simulation:** The receiver displays its window, received frames, acknowledgement messages, and their corresponding times.

**Conclusion:** Go-Back-N is a sliding window protocol that allows multiple frames to be transmitted before receiving acknowledgements. The sender uses a timer for the oldest unacknowledged frame, while the receiver maintains a window size of 1 to ensure sequential frame reception.
