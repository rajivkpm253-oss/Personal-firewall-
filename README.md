# Personal-firewall-import os

def block_ip(ip):
    os.system(f"sudo iptables -A INPUT -s {ip} -j DROP")
    print(f"Blocked IP: {ip}")

def allow_ip(ip):
    os.system(f"sudo iptables -A INPUT -s {ip} -j ACCEPT")
    print(f"Allowed IP: {ip}")

def block_port(port):
    os.system(f"sudo iptables -A INPUT -p tcp --dport {port} -j DROP")
    print(f"Blocked Port: {port}")

print("Personal Firewall")
print("1. Block IP")
print("2. Allow IP")
print("3. Block Port")
choice = input("Enter choice: ")

if choice == '1':
    ip = input("Enter IP to block: ")
    block_ip(ip)
elif choice == '2':
    ip = input("Enter IP to allow: ")
    allow_ip(ip)
elif choice == '3':
    port = input("Enter port to block: ")
    block_port(port)
else:
    print("Invalid choice")