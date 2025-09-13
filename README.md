Part 2: Understanding Peer-to-Peer Communication Functions

Now that you have user inputs ready, you’ll move to handling peer-to-peer communication using the lab_chat.py code. In this file, there are some preexisting functions to connect/become a peer-to-peer node, join a chat group, and get a communication channel to send and receive messages. Your job is to identify these functions and their parts, then integrate these functions into your functions.

    In your project create a README.md file
    For each function in the lab_chat.py file add the following to your README.md file:
        Full Function Header, and indicate the function name with a comment.

    # Example
    def chat_task(ctx, pipe, n, group):  # function name is chat_task
    def get_peer_node(username): # function name is get_peer_node
        username # I assume this is your username that we'll get from our get_username function
        # This function returns someting that looks like a Pyre Node to me (my peer node?)
    def join_group(node, group): #function name is join_group
        node # I assume this is my peer computer node
        group # I assume this is a group I want to join from our get_group function
        # This function returns nothing
    def get_channel(node, group): #function name is get_channel
        node # I assume this is my peer computer node
        group # I assume this is a group I want to joint from our get_group function
        # Yes it returns a zhelper, maybe a channel not sure

    List all parameters and what you think they are. Put "UNSURE" if you don't have a guess.

# Example
ctx: This is a ZeroMQ Connection Context
pipe: This is a communications pipe polled by ZeroMQ for messages.
n: This is the peer to peer node my chat app is connected as
group: This is the peer chat group I wanted to join

    Note if the function returns anything. If it does, note what you believe it returns, and make a final note about what you believe the function may do.

# Example
The chat_task method does not return anything, it appears to be the send/recieve manager.

