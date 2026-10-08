**Lab 6-1:**

Setting NAT interfaces:

On each router (once reached configure terminal):
  - `interface fastethernet 0/0`
  - `ip address <address> <mask>`
  - `no shutdown`
  - `exit`
  - `interface serial 0/0/0`
  - `ip address <address> <mask>`
  - `no shutdown`
  - `exit`

On second router (serial config) only:
  - `clock rate 64000`
  - `bandwidth 64`

Setting static NAT:
  - `interface fastethernet 0/0`
  - `ip nat inside`
  - `exit`
  - `interface serial 0/0/0`
  - `ip nat outside`
  - `exit`