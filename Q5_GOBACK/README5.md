# Practical: Simulation of Go-Back-N Sliding Window Protocol

## 1. Sender Code

```c
#include <stdio.h>

int main()
{
    int n, windowSize;
    int base = 1, nextFrame = 1;

    float Tt, Tp;
    float sendTime[100], ackTime[100];
    float nextSendTime = 0, currentTime;

    printf("Enter number of frames: ");
    scanf("%d", &n);

    printf("Enter sender window size: ");
    scanf("%d", &windowSize);

    printf("Enter transmission time (Tt): ");
    scanf("%f", &Tt);

    printf("Enter propagation time (Tp): ");
    scanf("%f", &Tp);

    if (n <= 0 || n > 100 || windowSize <= 0 ||
        Tt <= 0 || Tp < 0)
    {
        printf("Invalid input!\n");
        return 1;
    }

    printf("\n--- SENDER SIDE SIMULATION ---\n");

    while (base <= n)
    {
        if (nextFrame <= n &&
            nextFrame < base + windowSize)
        {
            currentTime = nextSendTime;

            sendTime[nextFrame] = currentTime;
            ackTime[nextFrame] = currentTime + Tt + 2 * Tp;

            printf("\nTime: %.2f\n", currentTime);
            printf("Sender Window: ");

            for (int i = base;
                 i < base + windowSize && i <= n; i++)
            {
                printf("[%d] ", i);
            }

            printf("\nFrame %d transmitted.\n", nextFrame);

            if (nextFrame == base)
            {
                printf("Timer started for Frame %d.\n", base);
                printf("Timer expiry time: %.2f\n", ackTime[base]);
            }

            nextSendTime += Tt;
            nextFrame++;
        }
        else
        {
            currentTime = ackTime[base];

            printf("\nTime: %.2f\n", currentTime);
            printf("ACK %d received.\n", base);
            printf("Timer stopped for Frame %d.\n", base);

            base++;

            if (base <= n)
            {
                printf("Sender window slides forward.\n");
                printf("New Sender Window: ");

                for (int i = base;
                     i < base + windowSize && i <= n; i++)
                {
                    printf("[%d] ", i);
                }

                printf("\n");

                printf("Timer started for Frame %d.\n", base);
                printf("Timer expiry time: %.2f\n", ackTime[base]);
            }

            if (nextSendTime < currentTime)
                nextSendTime = currentTime;
        }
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
    int base = 1, nextFrame = 1;

    float Tt, Tp;
    float sendTime[100], receiveTime[100];
    float ackTime[100];
    float nextSendTime = 0, currentTime;

    printf("Enter number of frames: ");
    scanf("%d", &n);

    printf("Enter sender window size: ");
    scanf("%d", &windowSize);

    printf("Enter transmission time (Tt): ");
    scanf("%f", &Tt);

    printf("Enter propagation time (Tp): ");
    scanf("%f", &Tp);

    if (n <= 0 || n > 100 || windowSize <= 0 ||
        Tt <= 0 || Tp < 0)
    {
        printf("Invalid input!\n");
        return 1;
    }

    // Calculate the sender's transmission schedule
    while (base <= n)
    {
        if (nextFrame <= n &&
            nextFrame < base + windowSize)
        {
            sendTime[nextFrame] = nextSendTime;

            receiveTime[nextFrame] =
                nextSendTime + Tt + Tp;

            ackTime[nextFrame] =
                nextSendTime + Tt + 2 * Tp;

            nextSendTime += Tt;
            nextFrame++;
        }
        else
        {
            currentTime = ackTime[base];

            base++;

            if (nextSendTime < currentTime)
                nextSendTime = currentTime;
        }
    }

    printf("\n--- RECEIVER SIDE SIMULATION ---\n");

    for (int i = 1; i <= n; i++)
    {
        printf("\nTime: %.2f\n", receiveTime[i]);

        printf("Receiver Window: [%d]\n", i);

        printf("Frame %d received successfully.\n", i);

        printf("ACK %d sent.\n", i);

        printf("ACK will reach sender at: %.2f\n",
               ackTime[i]);
    }

    printf("\nTotal Receiver Time: %.2f\n",
           receiveTime[n]);

    printf("\nAll frames received successfully.\n");

    return 0;
}
```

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