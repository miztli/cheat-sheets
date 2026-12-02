# Capacity Planning

### Estimating # of servers

Assumptions:
- 500 million (M) daily active users (DAU)
- Average of 20 requests per user per day
- Single server capacity (64 cores): 64,000 requests per second (RPS)

Calculation:

***RPS*** = (500M x 20) / 86400s = 115K

***Number of servers*** = RPS / RPS of server = 115K / 64000 ~= 2 servers

__NOTE:__ Always judge if numbers are reasonable. For example, estimating two servers for a service with millions of DAUs is likely incorrect. This calculation assumes even distribution of requests and the result we get is a lower bound of the respective resource.