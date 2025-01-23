# NetID and HostIDs 
Convert the IP and subnet mask to binary.

Take each octet of the IP (like 236.153.42.225) and subnet mask (like /22 → 255.255.252.0) and turn them into binary.
Do the AND bitwise operation between the IP and subnet mask.

This is where you compare each binary bit, column by column. Wherever both the IP and subnet mask have 1s, the result is 1. Otherwise, it’s 0.
The result is your NetID in binary.
Take the NetID and subtract it from the IP to get the HostID.

Subtraction happens bit by bit. The leftover part of the IP (what’s NOT covered by the subnet) is your HostID.
Figure out how many bits belong to NetID vs HostID.

The subnet mask (like /22) tells you how many bits belong to the NetID. For /22, the first 22 bits are for the NetID, and the remaining 32 - 22 = 10 bits are for the HostID.

# Binary subnet and ip

Step-by-Step Process for Converting an IP to Binary:
Take an octet (e.g., one number from the IP, like 192) and list the place values for 8 bits: 128, 64, 32, 16, 8, 4, 2, 1.

Figure out which place values add up to the number. Start with the largest (128) and see if it fits into the number. If it does, write a 1, and subtract that value. If it doesn’t, write a 0.

Repeat for the next place value until you’ve worked through all eight.

Combine the binary values for all four octets to get the full binary IP.
