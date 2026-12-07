# Practical: Simulation of Stop-and-Wait and Stop-and-Wait ARQ Protocol

## 1. Sender Code

```c
#include <stdio.h>

int main()
{
    int n, mode, lostFrame;
    float Tt, Tp;
    float currentTime = 0;
    float timeout, ackTime;

    printf("1. Stop and Wait\n");
    printf("2. Stop and Wait ARQ\n");

    printf("Enter protocol mode: ");
    scanf("%d", &mode);

    printf("Enter number of frames: ");
    scanf("%d", &n);

    printf("Enter transmission time (Tt): ");
    scanf("%f", &Tt);

    printf("Enter propagation time (Tp): ");
    scanf("%f", &Tp);

    if (mode == 2)
    {
        printf("Enter frame number to simulate loss (0 for no loss): ");
        scanf("%d", &lostFrame);
    }
    else
    {
        lostFrame = 0;
    }

    if (n <= 0 || n > 100 || Tt <= 0 || Tp < 0 ||
        (mode != 1 && mode != 2) ||
        lostFrame < 0 || lostFrame > n)
    {
        printf("Invalid input!\n");
        return 1;
    }

    timeout = 2 * Tt + 2 * Tp;

    printf("\n--- SENDER SIDE SIMULATION ---\n");

    for (int i = 1; i <= n; i++)
    {
        printf("\nSender Window: [%d]\n", i);

        printf("Time: %.2f\n", currentTime);
        printf("Frame %d transmitted.\n", i);

        printf("Timer started for Frame %d.\n", i);
        printf("Timer expiry time: %.2f\n",
               currentTime + timeout);

        if (mode == 2 && i == lostFrame)
        {
            printf("\nFrame %d is lost.\n", i);

            currentTime += timeout;

            printf("Time: %.2f\n", currentTime);
            printf("Timeout occurred for Frame %d.\n", i);

            printf("Retransmitting Frame %d.\n", i);
            printf("Timer restarted for Frame %d.\n", i);

            ackTime = currentTime + Tt + 2 * Tp;
        }
        else
        {
            ackTime = currentTime + Tt + 2 * Tp;
        }

        currentTime = ackTime;

        printf("ACK %d received at %.2f\n", i, currentTime);
        printf("Timer stopped for Frame %d.\n", i);
    }

    printf("\nTotal Sender Time: %.2f\n", currentTime);

    printf("\nAll frames transmitted successfully.\n");

    return 0;
}
```

## 2. Receiver Code

```c
#include <stdio.h>

int main()
{
    int n, mode, lostFrame;
    float Tt, Tp;
    float currentTime = 0;
    float timeout, receiveTime;

    printf("1. Stop and Wait\n");
    printf("2. Stop and Wait ARQ\n");

    printf("Enter protocol mode: ");
    scanf("%d", &mode);

    printf("Enter number of frames: ");
    scanf("%d", &n);

    printf("Enter transmission time (Tt): ");
    scanf("%f", &Tt);

    printf("Enter propagation time (Tp): ");
    scanf("%f", &Tp);

    if (mode == 2)
    {
        printf("Enter frame number to simulate loss (0 for no loss): ");
        scanf("%d", &lostFrame);
    }
    else
    {
        lostFrame = 0;
    }

    if (n <= 0 || n > 100 || Tt <= 0 || Tp < 0 ||
        (mode != 1 && mode != 2) ||
        lostFrame < 0 || lostFrame > n)
    {
        printf("Invalid input!\n");
        return 1;
    }

    timeout = 2 * Tt + 2 * Tp;

    printf("\n--- RECEIVER SIDE SIMULATION ---\n");

    for (int i = 1; i <= n; i++)
    {
        printf("\nReceiver Window: [%d]\n", i);

        if (mode == 2 && i == lostFrame)
        {
            printf("Frame %d was lost during transmission.\n", i);
            printf("Receiver is waiting for Frame %d.\n", i);

            currentTime += timeout;

            receiveTime = currentTime + Tt + Tp;

            printf("\nTime: %.2f\n", receiveTime);
            printf("Retransmitted Frame %d received successfully.\n", i);
        }
        else
        {
            receiveTime = currentTime + Tt + Tp;

            printf("\nTime: %.2f\n", receiveTime);
            printf("Frame %d received successfully.\n", i);
        }

        printf("ACK %d sent.\n", i);

        currentTime = receiveTime + Tp;

        printf("ACK %d reaches sender at %.2f\n", i, currentTime);
    }

    printf("\nTotal Receiver Time: %.2f\n",
           currentTime - Tp);

    printf("\nAll frames received successfully.\n");

    return 0;
}
```

## 3. Sender Code Explanation

1. **Protocol Mode:** The sender allows the user to select between Stop-and-Wait and Stop-and-Wait ARQ.

2. **Number of Frames:** The sender takes the total number of frames to be transmitted as input.

3. **Transmission Time (Tt):** It is the time required to transmit one frame.

4. **Propagation Time (Tp):** It is the time required for a frame or acknowledgement to travel between sender and receiver.

5. **Sender Window:** In Stop-and-Wait, the sender window size is always 1 because only one frame is transmitted at a time.

6. **Frame Transmission:** The sender transmits one frame and waits for its acknowledgement before sending the next frame.

7. **Timer:** After transmitting a frame, the sender starts a timer. The timer is stopped when the acknowledgement is received.

8. **Timeout in ARQ:** If a frame is lost and its acknowledgement is not received before the timer expires, a timeout occurs.

9. **Retransmission:** In Stop-and-Wait ARQ, the sender retransmits the lost frame and restarts its timer.

10. **Total Sender Time:** It is calculated using the time at which the sender receives the acknowledgement for the last frame.

## 4. Receiver Code Explanation

1. **Protocol Mode:** The receiver takes the selected protocol mode as input so that it can simulate normal Stop-and-Wait or Stop-and-Wait ARQ.

2. **Input:** The receiver takes the number of frames, transmission time (Tt), and propagation time (Tp) as input.

3. **Receiver Window:** The receiver window size is always 1 because it receives one frame at a time.

4. **Frame Reception:** The receiver accepts a frame after its transmission time and propagation delay.

5. **Acknowledgement:** After successfully receiving a frame, the receiver sends an acknowledgement (ACK) to the sender.

6. **Lost Frame:** In ARQ mode, if a frame is selected for loss, the receiver does not receive it during its first transmission.

7. **Retransmission:** The receiver waits for the sender to retransmit the lost frame and accepts it when it arrives successfully.

8. **Sequential Reception:** The receiver processes frames in order and sends acknowledgements for successfully received frames.

9. **Total Receiver Time:** It is calculated using the arrival time of the last frame.

**Conclusion:** Stop-and-Wait allows the sender to transmit one frame at a time and wait for its acknowledgement. Stop-and-Wait ARQ additionally uses timers and retransmission to recover from lost frames, ensuring reliable data transmission.