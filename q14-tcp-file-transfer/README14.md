# Practical: File Transfer Using TCP Socket Programming (Text, Audio and Video Files)

## 1.tcp Sender Code

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <string.h>
#include <unistd.h>
#include <dirent.h>
#include <arpa/inet.h>
#include <sys/socket.h>
#include <sys/stat.h>

#define PORT 9000
#define SERVER_IP "127.0.0.1"
#define BUFFER_SIZE 4096
#define SOURCE_DIR "source_files"

int sendAll(int sock, const void *data, size_t size)
{
    size_t sent = 0;
    const char *ptr = (const char *)data;

    while (sent < size)
    {
        ssize_t n = send(sock, ptr + sent, size - sent, 0);

        if (n <= 0)
            return 0;

        sent += n;
    }

    return 1;
}

uint64_t hostToNetwork64(uint64_t value)
{
    uint32_t high = htonl((uint32_t)(value >> 32));
    uint32_t low = htonl((uint32_t)value);

    return ((uint64_t)low << 32) | high;
}

int hasExtension(const char *name, const char *extension)
{
    size_t nameLen = strlen(name);
    size_t extLen = strlen(extension);

    if (nameLen < extLen)
        return 0;

    return strcmp(name + nameLen - extLen, extension) == 0;
}

int supportedFile(const char *name)
{
    return hasExtension(name, ".txt") ||
           hasExtension(name, ".mp3") ||
           hasExtension(name, ".mp4");
}

int sendFile(int sock, const char *filename)
{
    char path[512];
    char buffer[BUFFER_SIZE];

    snprintf(path, sizeof(path), "%s/%s",
             SOURCE_DIR, filename);

    FILE *fp = fopen(path, "rb");

    if (fp == NULL)
    {
        printf("Cannot open file: %s\n", path);
        return 0;
    }

    // Determine file size
    if (fseek(fp, 0, SEEK_END) != 0)
    {
        fclose(fp);
        return 0;
    }

    long length = ftell(fp);

    if (length < 0 || fseek(fp, 0, SEEK_SET) != 0)
    {
        fclose(fp);
        return 0;
    }

    size_t nameLength = strlen(filename);

    if (nameLength == 0 || nameLength > 255)
    {
        printf("Invalid filename.\n");
        fclose(fp);
        return 0;
    }

    uint16_t netNameLength = htons((uint16_t)nameLength);
    uint64_t netFileSize = hostToNetwork64((uint64_t)length);

    // Send filename length, file size and filename
    if (!sendAll(sock, &netNameLength, sizeof(netNameLength)) ||
        !sendAll(sock, &netFileSize, sizeof(netFileSize)) ||
        !sendAll(sock, filename, nameLength))
    {
        printf("Failed to send file information.\n");
        fclose(fp);
        return 0;
    }

    // Send file contents in chunks
    size_t bytesRead;

    while ((bytesRead = fread(buffer, 1, sizeof(buffer), fp)) > 0)
    {
        if (!sendAll(sock, buffer, bytesRead))
        {
            printf("File transfer failed.\n");
            fclose(fp);
            return 0;
        }
    }

    if (ferror(fp))
    {
        printf("Error reading file.\n");
        fclose(fp);
        return 0;
    }

    fclose(fp);

    printf("Sent: %s (%ld bytes)\n", filename, length);

    return 1;
}

int main(void)
{
    int sock;
    struct sockaddr_in serverAddress;
    int choice;
    char filename[256];
    char fullPath[512];
    char extension[5] = "";
    int success = 1;

    mkdir(SOURCE_DIR, 0777);

    sock = socket(AF_INET, SOCK_STREAM, 0);

    if (sock < 0)
    {
        perror("Socket creation failed");
        return 1;
    }

    memset(&serverAddress, 0, sizeof(serverAddress));
    serverAddress.sin_family = AF_INET;
    serverAddress.sin_port = htons(PORT);

    if (inet_pton(AF_INET, SERVER_IP,
                  &serverAddress.sin_addr) != 1)
    {
        printf("Invalid server IP address.\n");
        close(sock);
        return 1;
    }

    printf("1. Send a TXT file\n");
    printf("2. Send an MP3 file\n");
    printf("3. Send an MP4 file\n");
    printf("4. Send ALL supported files\n");
    printf("Enter your choice: ");

    if (scanf("%d", &choice) != 1)
    {
        printf("Invalid choice.\n");
        close(sock);
        return 1;
    }

    switch (choice)
    {
        case 1:
            strcpy(extension, ".txt");
            break;

        case 2:
            strcpy(extension, ".mp3");
            break;

        case 3:
            strcpy(extension, ".mp4");
            break;

        case 4:
            break;

        default:
            printf("Invalid choice.\n");
            close(sock);
            return 1;
    }

    // Connect to receiver
    if (connect(sock, (struct sockaddr *)&serverAddress,
                sizeof(serverAddress)) < 0)
    {
        perror("Connection failed. Start the receiver first");
        close(sock);
        return 1;
    }

    if (choice >= 1 && choice <= 3)
    {
        printf("Files must be inside '%s'.\n", SOURCE_DIR);
        printf("Enter filename (including extension): ");

        if (scanf("%255s", filename) != 1)
        {
            close(sock);
            return 1;
        }

        if (strchr(filename, '/') != NULL ||
            strchr(filename, '\\') != NULL ||
            !hasExtension(filename, extension))
        {
            printf("Invalid filename or file type.\n");
            close(sock);
            return 1;
        }

        snprintf(fullPath, sizeof(fullPath), "%s/%s",
                 SOURCE_DIR, filename);

        FILE *check = fopen(fullPath, "rb");

        if (check == NULL)
        {
            printf("File not found: %s\n", fullPath);
            close(sock);
            return 1;
        }

        fclose(check);

        success = sendFile(sock, filename);
    }
    else
    {
        DIR *dir = opendir(SOURCE_DIR);

        if (dir == NULL)
        {
            perror("Cannot open source folder");
            close(sock);
            return 1;
        }

        struct dirent *entry;
        int count = 0;

        while ((entry = readdir(dir)) != NULL)
        {
            if (!supportedFile(entry->d_name))
                continue;

            snprintf(fullPath, sizeof(fullPath), "%s/%s",
                     SOURCE_DIR, entry->d_name);

            // Skip subdirectories and other non-regular files
            struct stat fileInfo;

            if (stat(fullPath, &fileInfo) != 0 ||
                !S_ISREG(fileInfo.st_mode))
                continue;

            if (!sendFile(sock, entry->d_name))
            {
                success = 0;
                break;
            }

            count++;
        }

        closedir(dir);

        printf("Total files sent: %d\n", count);
    }

    // Send end-of-transfer marker if transfer succeeded
    if (success)
    {
        uint16_t endMarker = 0;
        success = sendAll(sock, &endMarker, sizeof(endMarker));
    }

    if (success)
        printf("Transfer completed.\n");
    else
        printf("Transfer did not complete successfully.\n");

    close(sock);

    return success ? 0 : 1;
}
```

## 2.tcp Receiver Code

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <sys/socket.h>
#include <sys/stat.h>

#define PORT 9000
#define BUFFER_SIZE 4096
#define SAVE_DIR "received_files"

int receiveAll(int sock, void *data, size_t size)
{
    size_t received = 0;
    char *ptr = (char *)data;

    while (received < size)
    {
        ssize_t n = recv(sock, ptr + received,
                         size - received, 0);

        if (n <= 0)
            return 0;

        received += n;
    }

    return 1;
}

uint64_t networkToHost64(uint64_t value)
{
    uint32_t high = ntohl((uint32_t)(value >> 32));
    uint32_t low = ntohl((uint32_t)value);

    return ((uint64_t)low << 32) | high;
}

int main(void)
{
    int serverSocket, clientSocket;
    struct sockaddr_in serverAddress;
    uint16_t nameLength;
    uint64_t fileSize;
    char filename[256];
    char path[512];
    char buffer[BUFFER_SIZE];

    mkdir(SAVE_DIR, 0777);

    serverSocket = socket(AF_INET, SOCK_STREAM, 0);

    if (serverSocket < 0)
    {
        perror("Socket creation failed");
        return 1;
    }

    int opt = 1;
    setsockopt(serverSocket, SOL_SOCKET, SO_REUSEADDR,
               &opt, sizeof(opt));

    memset(&serverAddress, 0, sizeof(serverAddress));
    serverAddress.sin_family = AF_INET;
    serverAddress.sin_addr.s_addr = INADDR_ANY;
    serverAddress.sin_port = htons(PORT);

    if (bind(serverSocket, (struct sockaddr *)&serverAddress,
             sizeof(serverAddress)) < 0)
    {
        perror("Bind failed");
        close(serverSocket);
        return 1;
    }

    if (listen(serverSocket, 5) < 0)
    {
        perror("Listen failed");
        close(serverSocket);
        return 1;
    }

    printf("Receiver is waiting on port %d...\n", PORT);

    clientSocket = accept(serverSocket, NULL, NULL);

    if (clientSocket < 0)
    {
        perror("Accept failed");
        close(serverSocket);
        return 1;
    }

    printf("Transmitter connected!\n");

    while (1)
    {
        if (!receiveAll(clientSocket, &nameLength,
                        sizeof(nameLength)))
            break;

        nameLength = ntohs(nameLength);

        // A zero-length filename signals the end
        if (nameLength == 0)
        {
            printf("All transfers completed.\n");
            break;
        }

        if (nameLength >= sizeof(filename))
        {
            printf("Invalid filename length.\n");
            break;
        }

        if (!receiveAll(clientSocket, &fileSize,
                        sizeof(fileSize)))
            break;

        fileSize = networkToHost64(fileSize);

        if (!receiveAll(clientSocket, filename, nameLength))
            break;

        filename[nameLength] = '\0';

        // Reject unsafe filenames
        if (strchr(filename, '/') != NULL ||
            strchr(filename, '\\') != NULL ||
            strcmp(filename, ".") == 0 ||
            strcmp(filename, "..") == 0)
        {
            printf("Unsafe filename received.\n");
            break;
        }

        snprintf(path, sizeof(path), "%s/%s",
                 SAVE_DIR, filename);

        FILE *fp = fopen(path, "wb");

        if (fp == NULL)
        {
            perror("Cannot create destination file");
            break;
        }

        uint64_t remaining = fileSize;
        int failed = 0;

        while (remaining > 0)
        {
            size_t chunk = remaining > BUFFER_SIZE
                         ? BUFFER_SIZE : (size_t)remaining;

            if (!receiveAll(clientSocket, buffer, chunk))
            {
                failed = 1;
                break;
            }

            if (fwrite(buffer, 1, chunk, fp) != chunk)
            {
                failed = 1;
                break;
            }

            remaining -= chunk;
        }

        fclose(fp);

        if (failed)
        {
            remove(path);
            printf("Transfer failed for %s.\n", filename);
            break;
        }

        printf("Received: %s (%llu bytes)\n",
               filename, (unsigned long long)fileSize);
    }

    close(clientSocket);
    close(serverSocket);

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
