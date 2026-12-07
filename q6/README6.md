# Practical: Simulation of Selective Repeat Sliding Window Protocol in Peer-to-Peer Mode

## 1. Sender Code

```c
#include <stdio.h>

int main()
{
    int n, windowSize;
    int acked[100] = {0};

    float Tt, Tp;
    float sendTime[100], ackTime[100];
    float currentTime = 0;

    printf("Enter number of frames: ");
    scanf("%d", &n);

    printf("Enter window size: ");
    scanf("%d", &windowSize);

    printf("Enter transmission time (Tt): ");
    scanf("%f", &Tt);

    printf("Enter propagation time (Tp): ");
    scanf("%f", &Tp);

    if (n <= 0 || n > 100 || windowSize <= 0 ||
        windowSize > n || Tt <= 0 || Tp < 0)
    {
        printf("Invalid input!\n");
        return 1;
    }

    printf("\n--- SELECTIVE REPEAT SENDER SIMULATION ---\n");

    for (int i = 1; i <= n; i++)
    {
        sendTime[i] = (i - 1) * Tt;
        ackTime[i] = sendTime[i] + Tt + 2 * Tp;
    }

    int base = 1;

    while (base <= n)
    {
        printf("\nTime: %.2f\n", currentTime);
        printf("Sender Window: ");

        for (int i = base;
             i < base + windowSize && i <= n; i++)
        {
            printf("[%d] ", i);
        }

        printf("\n");

        for (int i = base;
             i < base + windowSize && i <= n; i++)
        {
            if (!acked[i])
            {
                printf("Frame %d transmitted at %.2f\n",
                       i, sendTime[i]);

                printf("Timer started for Frame %d\n", i);
                printf("Timer expiry time: %.2f\n", ackTime[i]);
            }
        }

        int nextBase = base;

        while (nextBase <= n)
        {
            currentTime = ackTime[nextBase];

            acked[nextBase] = 1;

            printf("\nACK %d received at %.2f\n",
                   nextBase, currentTime);

            printf("Timer stopped for Frame %d\n", nextBase);

            nextBase++;
        }

        base = nextBase;
    }

    printf("\nTotal Sender Time: %.2f\n", ackTime[n]);

    printf("\nAll frames acknowledged successfully.\n");

    return 0;
}
```

## 2. Receiver Code

```c
#include <stdio.h>

int main()
{
    int n, windowSize;
    int received[100] = {0};

    float Tt, Tp;
    float sendTime[100], receiveTime[100];
    float ackTime[100];

    printf("Enter number of frames: ");
    scanf("%d", &n);

    printf("Enter window size: ");
    scanf("%d", &windowSize);

    printf("Enter transmission time (Tt): ");
    scanf("%f", &Tt);

    printf("Enter propagation time (Tp): ");
    scanf("%f", &Tp);

    if (n <= 0 || n > 100 || windowSize <= 0 ||
        windowSize > n || Tt <= 0 || Tp < 0)
    {
        printf("Invalid input!\n");
        return 1;
    }

    printf("\n--- SELECTIVE REPEAT RECEIVER SIMULATION ---\n");

    for (int i = 1; i <= n; i++)
    {
        sendTime[i] = (i - 1) * Tt;
        receiveTime[i] = sendTime[i] + Tt + Tp;
        ackTime[i] = sendTime[i] + Tt + 2 * Tp;
    }

    int base = 1;

    for (int i = 1; i <= n; i++)
    {
        printf("\nTime: %.2f\n", receiveTime[i]);

        printf("Receiver Window: ");

        for (int j = base;
             j < base + windowSize && j <= n; j++)
        {
            printf("[%d] ", j);
        }

        printf("\n");

        received[i] = 1;

        printf("Frame %d received successfully.\n", i);

        printf("ACK %d sent at %.2f\n",
               i, receiveTime[i]);

        printf("ACK will reach sender at %.2f\n",
               ackTime[i]);

        while (base <= n && received[base])
        {
            base++;
        }
    }

    printf("\nTotal Receiver Time: %.2f\n",
           receiveTime[n]);

    printf("\nAll frames received successfully.\n");

    return 0;
}
```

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