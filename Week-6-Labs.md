**Lab 6-1:**
  - setting NAT interfaces:

On each router (once reached configure terminal):
  - `interface fastethernet 0/0`
  - `ip address <address> <mask>`
  - `no shutdown`
  - `exit`
  - `interface serial 0/0/0`
  - `ip address <address> <mask>`
  - `no shutdown`
  - `exit`

- On second router (serial config) only:
  - `clock rate 64000`
  - `bandwidth 64`
