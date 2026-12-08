# Practical: File Transfer Using TCP Socket Programming (Text, Audio and Video Files)

## 1.tcp Sender Code
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <sys/socket.h>

#define PORT 8080
#define BUFFER_SIZE 4096

int sendAll(int sock, const void *buffer, size_t length)
{
    size_t total = 0;

    while (total < length)
    {
        ssize_t n = send(sock, (const char *)buffer + total,
                         length - total, 0);

        if (n <= 0)
            return -1;

        total += n;
    }

    return 0;
}

int recvAll(int sock, void *buffer, size_t length)
{
    size_t total = 0;

    while (total < length)
    {
        ssize_t n = recv(sock, (char *)buffer + total,
                         length - total, 0);

        if (n <= 0)
            return -1;

        total += n;
    }

    return 0;
}

int main()
{
    int sock;
    struct sockaddr_in server;

    char filepath[500];
    char filename[256] = {0};
    char buffer[BUFFER_SIZE];
    unsigned char sizeBytes[8];

    uint64_t fileSize;

    printf("TCP FILE TRANSFER - SENDER\n");
    printf("Enter file name: ");

    if (scanf("%499s", filepath) != 1)
        return 1;

    FILE *fp = fopen(filepath, "rb");

    if (fp == NULL)
    {
        perror("File not found");
        return 1;
    }

    char *baseName = strrchr(filepath, '/');
    baseName = (baseName == NULL) ? filepath : baseName + 1;

    if (strlen(baseName) == 0 ||
        strlen(baseName) >= sizeof(filename))
    {
        printf("Invalid filename.\n");
        fclose(fp);
        return 1;
    }

    strcpy(filename, baseName);

    fseek(fp, 0, SEEK_END);
    long fileLength = ftell(fp);
    rewind(fp);

    if (fileLength < 0)
    {
        printf("Unable to read file size.\n");
        fclose(fp);
        return 1;
    }

    fileSize = (uint64_t)fileLength;

    for (int i = 0; i < 8; i++)
        sizeBytes[7 - i] = (fileSize >> (i * 8)) & 255;

    sock = socket(AF_INET, SOCK_STREAM, 0);

    if (sock < 0)
    {
        perror("Socket creation failed");
        fclose(fp);
        return 1;
    }

    memset(&server, 0, sizeof(server));

    server.sin_family = AF_INET;
    server.sin_port = htons(PORT);
    server.sin_addr.s_addr = inet_addr("127.0.0.1");

    if (connect(sock, (struct sockaddr *)&server,
                sizeof(server)) < 0)
    {
        perror("Connection failed");
        fclose(fp);
        close(sock);
        return 1;
    }

    printf("Connected to server!\n");

    if (sendAll(sock, filename, 256) < 0 ||
        sendAll(sock, sizeBytes, 8) < 0)
    {
        printf("Failed to send file information.\n");
        fclose(fp);
        close(sock);
        return 1;
    }

    size_t n;
    int failed = 0;

    while ((n = fread(buffer, 1, BUFFER_SIZE, fp)) > 0)
    {
        if (sendAll(sock, buffer, n) < 0)
        {
            failed = 1;
            break;
        }
    }

    if (ferror(fp))
        failed = 1;

    fclose(fp);

    if (failed)
    {
        printf("File sending failed.\n");
        close(sock);
        return 1;
    }

    char ack[2];

    if (recvAll(sock, ack, 2) == 0 &&
        memcmp(ack, "OK", 2) == 0)
    {
        printf("File sent successfully!\n");
        printf("File Name : %s\n", filename);
        printf("File Size : %llu bytes\n",
               (unsigned long long)fileSize);
    }
    else
    {
        printf("Server did not confirm file reception.\n");
    }

    close(sock);

    return 0;
}

## 2.tcp Receiver Code

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <sys/socket.h>

#define PORT 8080
#define BUFFER_SIZE 4096

int recvAll(int sock, void *buffer, size_t length)
{
    size_t total = 0;

    while (total < length)
    {
        ssize_t n = recv(sock, (char *)buffer + total,
                         length - total, 0);

        if (n <= 0)
            return -1;

        total += n;
    }

    return 0;
}

int main()
{
    int serverSock, clientSock;
    struct sockaddr_in server;
    char filename[256];
    char buffer[BUFFER_SIZE];
    unsigned char sizeBytes[8];
    uint64_t fileSize = 0;

    serverSock = socket(AF_INET, SOCK_STREAM, 0);

    if (serverSock < 0)
    {
        perror("Socket creation failed");
        return 1;
    }

    int opt = 1;
    setsockopt(serverSock, SOL_SOCKET, SO_REUSEADDR,
               &opt, sizeof(opt));

    memset(&server, 0, sizeof(server));

    server.sin_family = AF_INET;
    server.sin_port = htons(PORT);
    server.sin_addr.s_addr = INADDR_ANY;

    if (bind(serverSock, (struct sockaddr *)&server,
             sizeof(server)) < 0)
    {
        perror("Bind failed");
        close(serverSock);
        return 1;
    }

    if (listen(serverSock, 5) < 0)
    {
        perror("Listen failed");
        close(serverSock);
        return 1;
    }

    printf("TCP FILE RECEIVER\n");
    printf("Server waiting on port %d...\n", PORT);

    while (1)
    {
        clientSock = accept(serverSock, NULL, NULL);

        if (clientSock < 0)
        {
            perror("Accept failed");
            continue;
        }

        printf("\nClient connected!\n");

        if (recvAll(clientSock, filename, 256) < 0 ||
            recvAll(clientSock, sizeBytes, 8) < 0)
        {
            printf("Failed to receive file information.\n");
            close(clientSock);
            continue;
        }

        filename[255] = '\0';

        if (filename[0] == '\0' ||
            strchr(filename, '/') ||
            strchr(filename, '\\'))
        {
            printf("Invalid filename.\n");
            close(clientSock);
            continue;
        }

        for (int i = 0; i < 8; i++)
            fileSize = (fileSize << 8) | sizeBytes[i];

        if (fileSize > 1000000000ULL)
        {
            printf("File too large.\n");
            close(clientSock);
            continue;
        }

        char outputName[300];

        snprintf(outputName, sizeof(outputName),
                 "received_%s", filename);

        FILE *fp = fopen(outputName, "wb");

        if (fp == NULL)
        {
            perror("File creation failed");
            close(clientSock);
            continue;
        }

        uint64_t received = 0;
        int failed = 0;

        while (received < fileSize)
        {
            size_t chunk = (fileSize - received > BUFFER_SIZE)
                           ? BUFFER_SIZE
                           : (size_t)(fileSize - received);

            ssize_t n = recv(clientSock, buffer, chunk, 0);

            if (n <= 0)
            {
                failed = 1;
                break;
            }

            if (fwrite(buffer, 1, n, fp) != (size_t)n)
            {
                failed = 1;
                break;
            }

            received += n;
        }

        fclose(fp);

        if (failed)
        {
            printf("File transfer failed.\n");
            remove(outputName);
        }
        else
        {
            printf("File received successfully!\n");
            printf("File Name : %s\n", outputName);
            printf("File Size : %llu bytes\n",
                   (unsigned long long)fileSize);

            if (send(clientSock, "OK", 2, 0) != 2)
                printf("Acknowledgement failed.\n");
        }

        close(clientSock);
        printf("Waiting for next file...\n");
    }

    close(serverSock);
    return 0;
}

```
## udp reciver
#include "file_transfer.h"
#include <libgen.h>

static void setup_working_directory(void)
{
    char exePath[1024];
    ssize_t len = readlink("/proc/self/exe", exePath, sizeof(exePath) - 1);
    if (len != -1)
    {
        exePath[len] = '\0';
        char *dir = dirname(exePath);
        if (dir && strcmp(dir, ".") != 0)
        {
            chdir(dir);
        }
    }
}

int main(void)
{
    setup_working_directory();

    int sockfd;
    struct sockaddr_in server, sender;
    socklen_t senderLen = sizeof(sender);

    FilePacket packet;
    AckPacket ack;

    FILE *fp = NULL;
    char outputPath[512] = "";
    uint64_t expectedSize = 0;
    uint64_t receivedSize = 0;
    int expectedSeq = 1;
    int transferStarted = 0;

    mkdir("received_files", 0755);

    sockfd = socket(AF_INET, SOCK_DGRAM, 0);

    if (sockfd < 0)
    {
        perror("Socket creation failed");
        return 1;
    }

    memset(&server, 0, sizeof(server));
    server.sin_family = AF_INET;
    server.sin_port = htons(PORT);
    server.sin_addr.s_addr = INADDR_ANY;

    if (bind(sockfd, (struct sockaddr *)&server,
             sizeof(server)) < 0)
    {
        perror("Bind failed");
        close(sockfd);
        return 1;
    }

    // One-second timeout is also used while waiting for duplicate ENDs.
    struct timeval timeout = {1, 0};

    setsockopt(sockfd, SOL_SOCKET, SO_RCVTIMEO,
               &timeout, sizeof(timeout));

    printf("UDP file receiver listening on port %d...\n", PORT);
    printf("Waiting for a file...\n");

    while (1)
    {
        senderLen = sizeof(sender);

        ssize_t n = recvfrom(
            sockfd, &packet, sizeof(packet), 0,
            (struct sockaddr *)&sender, &senderLen
        );

        if (n < 0)
        {
            if (errno == EAGAIN || errno == EWOULDBLOCK)
                continue;

            perror("recvfrom");
            break;
        }

        if (n != sizeof(packet))
        {
            printf("Invalid packet received.\n");
            continue;
        }

        if (packet.type == START_PACKET)
        {
            // Only accept a simple filename, not a path.
            if (strchr(packet.filename, '/') != NULL ||
                strchr(packet.filename, '\\') != NULL ||
                strstr(packet.filename, "..") != NULL ||
                packet.filename[0] == '\0' ||
                packet.fileSize > 1000000000ULL)
            {
                printf("Invalid filename or file too large.\n");
                continue;
            }

            if (!transferStarted)
            {
                snprintf(outputPath, sizeof(outputPath),
                         "received_files/%s", packet.filename);

                fp = fopen(outputPath, "wb");

                if (fp == NULL)
                {
                    perror("Cannot create output file");
                    continue;
                }

                expectedSize = packet.fileSize;
                receivedSize = 0;
                expectedSeq = 1;
                transferStarted = 1;

                printf("\nReceiving file: %s\n", packet.filename);
                printf("Expected size: %llu bytes\n",
                       (unsigned long long)expectedSize);
            }

            ack.ack = 0;
            sendto(sockfd, &ack, sizeof(ack), 0,
                   (struct sockaddr *)&sender, senderLen);
        }
        else if (packet.type == DATA_PACKET && transferStarted)
        {
            if (packet.dataLen < 1 ||
                packet.dataLen > CHUNK_SIZE)
                continue;

            if (packet.seq == expectedSeq)
            {
                if (receivedSize + (uint64_t)packet.dataLen >
                    expectedSize)
                {
                    printf("Unexpected extra data; aborting.\n");
                    fclose(fp);
                    fp = NULL;
                    transferStarted = 0;
                    continue;
                }

                size_t written = fwrite(
                    packet.data, 1, packet.dataLen, fp
                );

                if (written != (size_t)packet.dataLen)
                {
                    perror("File write failed");
                    fclose(fp);
                    fp = NULL;
                    transferStarted = 0;
                    continue;
                }

                receivedSize += written;
                printf("Received packet %d (%d bytes)\n",
                       packet.seq, packet.dataLen);

                expectedSeq++;
            }

            // ACK the most recently accepted packet, including duplicates.
            if (packet.seq < expectedSeq)
            {
                ack.ack = packet.seq;

                sendto(sockfd, &ack, sizeof(ack), 0,
                       (struct sockaddr *)&sender, senderLen);
            }
        }
        else if (packet.type == END_PACKET && transferStarted)
        {
            if (packet.seq != expectedSeq ||
                receivedSize != expectedSize)
            {
                printf("End packet received, but size/sequence mismatches.\n");
                continue;
            }

            if (fclose(fp) != 0)
            {
                perror("File close failed");
                fp = NULL;
                transferStarted = 0;
                continue;
            }

            fp = NULL;
            transferStarted = 0;

            char fullPath[1024];
            if (realpath(outputPath, fullPath) != NULL)
                printf("\nFile saved to: %s\n", fullPath);
            else
                printf("\nFile saved to: %s\n", outputPath);
            printf("Received %llu of %llu bytes.\n",
                   (unsigned long long)receivedSize,
                   (unsigned long long)expectedSize);

            ack.ack = packet.seq;

            sendto(sockfd, &ack, sizeof(ack), 0,
                   (struct sockaddr *)&sender, senderLen);

            printf("Transfer completed. Waiting briefly for duplicate final packets...\n");

            /*
               Keep the receiver alive briefly so it can acknowledge
               a retransmitted END if the original ACK was lost.
            */
            for (int i = 0; i < 6; i++)
            {
                senderLen = sizeof(sender);

                ssize_t extra = recvfrom(
                    sockfd, &packet, sizeof(packet), 0,
                    (struct sockaddr *)&sender, &senderLen
                );

                if (extra == sizeof(packet) &&
                    packet.type == END_PACKET &&
                    packet.seq == expectedSeq)
                {
                    ack.ack = packet.seq;

                    sendto(sockfd, &ack, sizeof(ack), 0,
                           (struct sockaddr *)&sender, senderLen);
                }
            }

            printf("Receiver ready for another file.\n");
        }
    }

    if (fp != NULL)
        fclose(fp);

    close(sockfd);
    return 0;
}
## udp sender
#include "file_transfer.h"
#include <libgen.h>

static void setup_working_directory(void)
{
    char exePath[1024];
    ssize_t len = readlink("/proc/self/exe", exePath, sizeof(exePath) - 1);
    if (len != -1)
    {
        exePath[len] = '\0';
        char *dir = dirname(exePath);
        if (dir && strcmp(dir, ".") != 0)
        {
            chdir(dir);
        }
    }
}

static int sendReliable(int sockfd, struct sockaddr_in *receiver,
                        FilePacket *packet)
{
    socklen_t addrLen = sizeof(*receiver);

    for (int attempt = 0; attempt < MAX_RETRIES; attempt++)
    {
        if (sendto(sockfd, packet, sizeof(*packet), 0,
                   (struct sockaddr *)receiver, addrLen) < 0)
        {
            perror("sendto");
            return 0;
        }

        AckPacket ack;
        struct sockaddr_in from;
        socklen_t fromLen = sizeof(from);

        ssize_t n = recvfrom(sockfd, &ack, sizeof(ack), 0,
                             (struct sockaddr *)&from, &fromLen);

        if (n == sizeof(ack) &&
            from.sin_addr.s_addr == receiver->sin_addr.s_addr &&
            from.sin_port == receiver->sin_port &&
            ack.ack == packet->seq)
        {
            return 1;
        }

        printf("Timeout or incorrect ACK; retry %d/%d\n",
               attempt + 1, MAX_RETRIES);
    }

    return 0;
}

int main(void)
{
    setup_working_directory();

    int sockfd;
    FILE *fp;
    char filepath[512];
    char filename[MAX_FILENAME];

    struct sockaddr_in receiver;
    FilePacket packet;

    printf("UDP FILE TRANSFER - SENDER\n");
    printf("Enter file path to send:\n");
    printf("Examples: sample.sh, sample.txt, sample.mp3, sample.mp4\n");
    printf("File path: ");

    if (scanf("%511s", filepath) != 1)
        return 1;

    fp = fopen(filepath, "rb");

    if (fp == NULL)
    {
        char fallback[600];
        snprintf(fallback, sizeof(fallback), "sender_files/%s", filepath);
        fp = fopen(fallback, "rb");
    }

    if (fp == NULL)
    {
        perror("Cannot open file");
        return 1;
    }

    // Extract filename from the path.
    const char *base = strrchr(filepath, '/');
    base = (base == NULL) ? filepath : base + 1;

    if (strlen(base) == 0 || strlen(base) >= sizeof(filename))
    {
        printf("Invalid filename.\n");
        fclose(fp);
        return 1;
    }

    strcpy(filename, base);

    // Determine file size.
    if (fseek(fp, 0, SEEK_END) != 0)
    {
        perror("fseek");
        fclose(fp);
        return 1;
    }

    long fileSize = ftell(fp);

    if (fileSize < 0 || fseek(fp, 0, SEEK_SET) != 0)
    {
        perror("File size/seek error");
        fclose(fp);
        return 1;
    }

    sockfd = socket(AF_INET, SOCK_DGRAM, 0);

    if (sockfd < 0)
    {
        perror("Socket creation failed");
        fclose(fp);
        return 1;
    }

    // Wait up to one second for an ACK.
    struct timeval timeout = {1, 0};

    setsockopt(sockfd, SOL_SOCKET, SO_RCVTIMEO,
               &timeout, sizeof(timeout));

    memset(&receiver, 0, sizeof(receiver));
    receiver.sin_family = AF_INET;
    receiver.sin_port = htons(PORT);

    // Change this IP to the receiver machine's IP for two machines.
    inet_pton(AF_INET, "127.0.0.1", &receiver.sin_addr);

    memset(&packet, 0, sizeof(packet));
    packet.type = START_PACKET;
    packet.seq = 0;
    packet.fileSize = (uint64_t)fileSize;
    strcpy(packet.filename, filename);

    printf("\nSending file: %s (%ld bytes)\n", filename, fileSize);

    if (!sendReliable(sockfd, &receiver, &packet))
    {
        printf("Failed to establish transfer.\n");
        fclose(fp);
        close(sockfd);
        return 1;
    }

    int seq = 1;
    size_t bytesRead;

    while ((bytesRead = fread(packet.data, 1, CHUNK_SIZE, fp)) > 0)
    {
        packet.type = DATA_PACKET;
        packet.seq = seq++;
        packet.dataLen = (int)bytesRead;
        packet.fileSize = 0;
        packet.filename[0] = '\0';

        if (!sendReliable(sockfd, &receiver, &packet))
        {
            printf("Transfer failed at packet %d.\n", packet.seq);
            fclose(fp);
            close(sockfd);
            return 1;
        }

        printf("Sent packet %d (%zu bytes)\n",
               packet.seq, bytesRead);
    }

    if (ferror(fp))
    {
        perror("File read failed");
        fclose(fp);
        close(sockfd);
        return 1;
    }

    fclose(fp);

    memset(&packet, 0, sizeof(packet));
    packet.type = END_PACKET;
    packet.seq = seq;

    if (!sendReliable(sockfd, &receiver, &packet))
    {
        printf("Final acknowledgement not received.\n");
        close(sockfd);
        return 1;
    }

    printf("\nFile transferred successfully!\n");

    close(sockfd);
    return 0;
}

## 3. Sender Code Explanation

1. **Header Files:** The program includes libraries for input/output, file handling, memory operations, directory handling and TCP socket communication.

2. **Constants:**
   - `PORT` specifies the communication port as 9000.
   - `SERVER_IP` stores the receiver's IP address.
   - `BUFFER_SIZE` defines the size of the temporary data buffer.
   - `SOURCE_DIR` specifies the folder containing the files to be transferred.

3. **sendAll():** Sends the complete data even if the `send()` function transmits only a part of it in one call.

4. **hostToNetwork64():** Converts the 64-bit file size into network byte order before transmission.

5. **File Extension Checking:** `hasExtension()` checks the file extension, while `supportedFile()` identifies TXT, MP3 and MP4 files.

6. **sendFile():**
   - Opens the selected file in binary mode using `fopen()`.
   - Calculates the file size using `fseek()` and `ftell()`.
   - Sends the filename length, file size and filename.
   - Reads the file in chunks using `fread()` and sends each chunk using `sendAll()`.

7. **Socket Creation:** `socket()` creates a TCP socket for communication.

8. **User Choice:** The sender provides four options:
   - Send a text file (`.txt`).
   - Send an audio file (`.mp3`).
   - Send a video file (`.mp4`).
   - Send all supported files.

9. **Connection:** `connect()` establishes a TCP connection with the receiver.

10. **File Selection:** For individual transfers, the user enters the filename. For option 4, the program scans the source folder and selects all supported files.

11. **Transfer Completion:** After sending all selected files, the sender transmits a zero-length filename marker to indicate that the transfer is complete.

12. **Closing Connection:** `close()` closes the socket after the transfer.

## 4. Receiver Code Explanation

1. **Header Files:** The program includes libraries for file handling, memory operations, network communication and directory creation.

2. **Constants:**
   - `PORT` specifies port number 9000.
   - `BUFFER_SIZE` defines the temporary buffer size.
   - `SAVE_DIR` specifies the folder where received files are stored.

3. **receiveAll():** Receives the complete requested amount of data, even if `recv()` receives only a portion in one call.

4. **networkToHost64():** Converts the received 64-bit file size from network byte order into host byte order.

5. **Socket Creation:** `socket()` creates the receiver's TCP socket.

6. **Server Setup:**
   - `bind()` assigns port 9000 to the receiver.
   - `listen()` waits for incoming connections.
   - `accept()` accepts the connection from the sender.

7. **Receiving File Information:** The receiver gets the filename length, file size and filename from the sender.

8. **File Creation:** `fopen()` opens a new file in binary write mode (`wb`) inside the received_files folder.

9. **Receiving File Contents:** The receiver uses `receiveAll()` to receive file data in chunks and `fwrite()` to write those chunks into the destination file.

10. **File Completion:** After receiving the complete file, the receiver closes it and displays its name and size.

11. **End Marker:** When the receiver gets a filename length of zero, it understands that all file transfers are complete and exits the receiving loop.

12. **Closing Connection:** Finally, `close()` closes the client and server sockets.

## 5. Conclusion

The TCP socket-based file transfer program was implemented successfully. It transfers text, audio and video files from the sender to the receiver using a wired network connection. TCP provides reliable and ordered data delivery, while files are transferred in chunks and stored in the receiver's destination folder.
