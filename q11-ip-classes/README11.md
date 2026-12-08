# Classful IP Address Classification (Finding Network and Host Information)

## 1. Program Code

## server side 
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <sys/socket.h>

int main()
{
    int serverSocket, clientSocket;
    struct sockaddr_in server, client;
    socklen_t clientSize;

    char ip[50];
    char result[1000];
    char ipType[50];

    int a, b, c, d;
    char extra;

    serverSocket = socket(AF_INET, SOCK_STREAM, 0);

    if (serverSocket < 0)
    {
        printf("Socket creation failed\n");
        return 1;
    }

    server.sin_family = AF_INET;
    server.sin_port = htons(8080);
    server.sin_addr.s_addr = INADDR_ANY;

    if (bind(serverSocket, (struct sockaddr *)&server,
             sizeof(server)) < 0)
    {
        printf("Bind failed\n");
        return 1;
    }

    listen(serverSocket, 5);

    printf("Server waiting for client...\n");

    clientSize = sizeof(client);

    clientSocket = accept(serverSocket,
                          (struct sockaddr *)&client,
                          &clientSize);

    if (clientSocket < 0)
    {
        printf("Accept failed\n");
        return 1;
    }

    printf("Client connected.\n");

    while (1)
    {
        memset(ip, '\0', sizeof(ip));

        int n = read(clientSocket, ip, sizeof(ip) - 1);

        if (n <= 0)
            break;

        ip[n] = '\0';

        if (strcmp(ip, "exit") == 0)
            break;

        // Validate IP address format
        if (sscanf(ip, "%d.%d.%d.%d%c",
                   &a, &b, &c, &d, &extra) != 4)
        {
            strcpy(result, "Invalid IP Address\n");
            write(clientSocket, result, strlen(result));
            continue;
        }

        // Validate octet ranges
        if (a < 0 || a > 255 ||
            b < 0 || b > 255 ||
            c < 0 || c > 255 ||
            d < 0 || d > 255)
        {
            strcpy(result, "Invalid IP Address\n");
            write(clientSocket, result, strlen(result));
            continue;
        }

        // Identify IP address type
        if (a == 127)
        {
            strcpy(ipType, "Loopback");
        }
        else if (a == 10 ||
                 (a == 172 && b >= 16 && b <= 31) ||
                 (a == 192 && b == 168))
        {
            strcpy(ipType, "Private");
        }
        else if (a == 169 && b == 254)
        {
            strcpy(ipType, "Link-local");
        }
        else if (a == 100 && b >= 64 && b <= 127)
        {
            strcpy(ipType, "Shared (CGNAT)");
        }
        else if (a >= 224 && a <= 239)
        {
            strcpy(ipType, "Multicast");
        }
        else if (a == 255 && b == 255 &&
                 c == 255 && d == 255)
        {
            strcpy(ipType, "Limited Broadcast");
        }
        else if (a == 0 || a >= 240)
        {
            strcpy(ipType, "Reserved");
        }
        else
        {
            strcpy(ipType, "Public");
        }

        // Identify IP address class
        if (a >= 1 && a <= 126)
        {
            sprintf(result,
                    "IP Address        : %s\n"
                    "Class             : A\n"
                    "Type              : %s\n"
                    "No. of Networks   : 2^7 - 2 = 126\n"
                    "Hosts / Network   : 2^24 - 2 = 16777214\n"
                    "LBA               : %d.0.0.0\n"
                    "DBA               : %d.255.255.255\n",
                    ip, ipType, a, a);
        }

        else if (a >= 128 && a <= 191)
        {
            sprintf(result,
                    "IP Address        : %s\n"
                    "Class             : B\n"
                    "Type              : %s\n"
                    "No. of Networks   : 2^14 = 16384\n"
                    "Hosts / Network   : 2^16 - 2 = 65534\n"
                    "LBA               : %d.%d.0.0\n"
                    "DBA               : %d.%d.255.255\n",
                    ip, ipType, a, b, a, b);
        }

        else if (a >= 192 && a <= 223)
        {
            sprintf(result,
                    "IP Address        : %s\n"
                    "Class             : C\n"
                    "Type              : %s\n"
                    "No. of Networks   : 2^21 = 2097152\n"
                    "Hosts / Network   : 2^8 - 2 = 254\n"
                    "LBA               : %d.%d.%d.0\n"
                    "DBA               : %d.%d.%d.255\n",
                    ip, ipType, a, b, c, a, b, c);
        }

        else if (a >= 224 && a <= 239)
        {
            sprintf(result,
                    "IP Address        : %s\n"
                    "Class             : D\n"
                    "Type              : %s\n"
                    "No. of Networks   : Not Applicable\n"
                    "Hosts / Network   : Not Applicable\n"
                    "LBA               : Not Applicable\n"
                    "DBA               : Not Applicable\n",
                    ip, ipType);
        }

        else if (a >= 240 && a <= 255)
        {
            sprintf(result,
                    "IP Address        : %s\n"
                    "Class             : E\n"
                    "Type              : %s\n"
                    "No. of Networks   : Not Applicable\n"
                    "Hosts / Network   : Not Applicable\n"
                    "LBA               : Not Applicable\n"
                    "DBA               : Not Applicable\n",
                    ip, ipType);
        }

        else
        {
            sprintf(result,
                    "IP Address        : %s\n"
                    "Class             : Reserved\n"
                    "Type              : %s\n",
                    ip, ipType);
        }

        write(clientSocket, result, strlen(result));
    }

    close(clientSocket);
    close(serverSocket);

    return 0;
}
## client side

#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <sys/socket.h>

int main()
{
    int clientSocket;
    struct sockaddr_in server;

    char ip[50];
    char result[1000];

    clientSocket = socket(AF_INET, SOCK_STREAM, 0);

    if (clientSocket < 0)
    {
        printf("Socket creation failed\n");
        return 1;
    }

    server.sin_family = AF_INET;
    server.sin_port = htons(8080);
    server.sin_addr.s_addr = inet_addr("127.0.0.1");

    if (connect(clientSocket,
                (struct sockaddr *)&server,
                sizeof(server)) < 0)
    {
        printf("Connection failed\n");
        return 1;
    }

    printf("Connected to server.\n");

    while (1)
    {
        printf("\nEnter IP address (or exit): ");
        scanf("%49s", ip);

        write(clientSocket, ip, strlen(ip) + 1);

        if (strcmp(ip, "exit") == 0)
            break;

        memset(result, '\0', sizeof(result));

        read(clientSocket, result, sizeof(result) - 1);

        printf("\n----------- RESULT -----------\n");
        printf("%s", result);
        printf("------------------------------\n");
    }

    close(clientSocket);

    return 0;
}

## 2. Program Explanation

1. **Header File and MAX:** The program includes `stdio.h` for input/output operations. `MAX` is defined as 100, which represents the maximum number of IP addresses that can be entered.

2. **Variable Declaration:** `a`, `b`, `c`, and `d` store the four octets of each IP address. Different character arrays are used to store the IP address, class name, number of networks, number of hosts, LBA and DBA.

3. **Taking Number of IP Addresses:** The program asks the user how many IP addresses they want to enter. It checks whether the number is valid and does not exceed 100.

4. **Taking IP Addresses:** A `for` loop is used to accept all IP addresses from the user. The `scanf()` function separates each IP address into four octets.

5. **IP Address Validation:** The program checks whether all four octets are within the valid range of 0 to 255. If the format or range is incorrect, it displays an error message and terminates.

6. **Storing IP Address:** The `snprintf()` function combines the four octets and stores the complete IP address in the `ip` array.

7. **Limited Broadcast Address (LBA):** The program assigns `255.255.255.255` as the Limited Broadcast Address for valid class A, B and C addresses.

8. **Class A:** If the first octet is between 1 and 126, the IP address belongs to Class A. The program stores 126 networks and 16777214 hosts. The Directed Broadcast Address is generated by keeping the first octet unchanged and setting the remaining three octets to 255.

9. **Class B:** If the first octet is between 128 and 191, the IP address belongs to Class B. The program stores 16384 networks and 65534 hosts. The last two octets are set to 255 to generate the DBA.

10. **Class C:** If the first octet is between 192 and 223, the IP address belongs to Class C. The program stores 2097152 networks and 254 hosts. The last octet is set to 255 to generate the DBA.

11. **Class D:** If the first octet is between 224 and 239, the IP address belongs to Class D. The number of networks, hosts and DBA are displayed as `N/A`.

12. **Class E:** If the first octet is between 240 and 255, the IP address belongs to Class E. The number of networks, hosts and DBA are also displayed as `N/A`.

13. **Special Addresses:** If the first octet is 0 or 127, the program classifies the address as Special and displays `-` for the network, host and broadcast information.

14. **Displaying the Table:** Finally, the program uses `printf()` to display all the IP addresses along with their classes, number of networks, number of hosts, LBA and DBA in a properly formatted table.

## 3. Conclusion

This program classifies IPv4 addresses into Class A, B, C, D and E based on their first octet. It also calculates the number of networks, number of hosts, Limited Broadcast Address (LBA) and Directed Broadcast Address (DBA) for the respective IP classes.
