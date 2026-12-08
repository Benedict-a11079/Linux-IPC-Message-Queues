# Linux-IPC-Message-Queues
Linux IPC-Message Queues

# AIM:
To write a C program that receives a message from message queue and display them

# DESIGN STEPS:

### Step 1:

Navigate to any Linux environment installed on the system or installed inside a virtual environment like virtual box/vmware or online linux JSLinux (https://bellard.org/jslinux/vm.html?url=alpine-x86.cfg&mem=192) or docker.

### Step 2:

Write the C Program using Linux message queues API 

### Step 3:

Execute the C Program for the desired output. 

# PROGRAM:

## C program that receives a message from message queue and display them


 #include <stdio.h>
 #include <sys/ipc.h>
 #include <sys/msg.h>

struct message {
    long type;
    char text[100];
};

int main() {
    key_t key = ftok(".", 'a');
    int msgid = msgget(key, 0666 | IPC_CREAT);
    struct message msg;
    
    printf("Waiting for message...\n");
    msgrcv(msgid, &msg, sizeof(msg.text), 1, 0);
    printf("Received: %s\n", msg.text);
    
    return 0;
}

nano sender.c

 #include <stdio.h>
 #include <sys/ipc.h>
 #include <sys/msg.h>
 #include <string.h>

struct message {
    long type;
    char text[100];
};

int main() {
    key_t key = ftok(".", 'a');
    int msgid = msgget(key, 0666 | IPC_CREAT);
    struct message msg;
    
    msg.type = 1;
    strcpy(msg.text, "Hello Thaarakeshwar");
    
    msgsnd(msgid, &msg, sizeof(msg.text), 0);
    printf("Sent: %s\n", msg.text);
    
    return 0;
}
gcc receiver.c -o receiver

./receiver

gcc sender.c -o sender

./sender



## OUTPUT

<img width="3444" height="1088" alt="Gemini_Generated_Image_pdk3jdpdk3jdpdk3 (1)" src="https://github.com/user-attachments/assets/3c4426d2-ce11-45df-b57f-b6daa1383957" />

<img width="2512" height="1397" alt="Gemini_Generated_Image_pdk3jdpdk3jdpdk3" src="https://github.com/user-attachments/assets/c58b5258-ebc2-4051-8ff0-c82a535c9258" />


# RESULT:
The programs are executed successfully.
