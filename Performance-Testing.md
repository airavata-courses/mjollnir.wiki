# Load Testing

We used the JMeter tool to see if all of our services loads were balanced. It assists us in analyzing service's behavior when we submit a big number of requests to the services. we utilized the ultimate thread group plugin of JMeter to pass high load and made few graphs to depict various metrics under the load like throughput, latency, response time, etc.

The purpose is to understand the amount of concurrent users that our program can support, and desired scalability to allow more users to access it.

# Data-retrieval Service
The following graphs are created for this service.
[1. Throughput vs load, 2. Response latency vs time, 3. Response time vs threads, 4. transactions per sec]
<img width="956" alt="jp@gc - Bytes Throughput Over Time" src="https://user-images.githubusercontent.com/87549236/157170774-01b22b8a-83f3-4728-8631-663faf208083.png">
<img width="942" alt="jp@gc - Response Latencies Over Time" src="https://user-images.githubusercontent.com/87549236/157170785-6d058f46-31ce-4a89-b1cb-24abc3ac8d48.png">
<img width="942" alt="jp@gc - Response Times vs Threads" src="https://user-images.githubusercontent.com/87549236/157170807-e8bb1ddd-db02-4370-88fa-7ff39769cae8.png">
<img width="982" alt="jp@gc - Transactions per Second" src="https://user-images.githubusercontent.com/87549236/157170822-45b76cc8-9486-43a2-aeae-b49333e6d37f.png">

# User Authentication Service
The following graphs are created for this service.
[1. Throughput vs load, 2. Response latency vs time, 3. Response time vs threads, 4. transactions per sec]

<img width="950" alt="jp@gc - Bytes Throughput Over Time" src="https://user-images.githubusercontent.com/87549236/157171038-ad5a7501-e290-45c4-822e-bd39d9585164.png">
<img width="950" alt="jp@gc - Response Latencies Over Time" src="https://user-images.githubusercontent.com/87549236/157171051-2cfca0eb-5ea1-40ff-b06b-9605197fc9e9.png">
<img width="950" alt="jp@gc - Response Times vs Threads" src="https://user-images.githubusercontent.com/87549236/157171064-8143eb43-ae3f-4654-9cb3-f60cfb94f78c.png">
<img width="950" alt="jp@gc - Transactions per Second" src="https://user-images.githubusercontent.com/87549236/157171082-554f8f02-78d5-4a9d-bcef-debaeb1742fe.png">

# Stations Service
The following graphs are created for this service.
[1. Throughput vs load, 2. Response latency vs time, 3. Response time vs threads, 4. transactions per sec]

<img width="950" alt="jp@gc - Bytes Throughput Over Time" src="https://user-images.githubusercontent.com/87549236/157171420-6aca11b7-34da-49c1-9933-c251195cd4e2.png">
<img width="950" alt="jp@gc - Response Latencies Over Time" src="https://user-images.githubusercontent.com/87549236/157171439-593462f4-badd-4a0f-a367-987d8353556a.png">
<img width="950" alt="jp@gc - Response Times vs Threads" src="https://user-images.githubusercontent.com/87549236/157171451-9c59cc38-1905-4b60-940b-cf6f8dcad772.png">
<img width="950" alt="jp@gc - Transactions per Second" src="https://user-images.githubusercontent.com/87549236/157171457-c370b532-955f-425e-ad13-d8d57df53fd5.png">

# Observations
The throughput increased as there has been steady raise in load, and the response latency time dropped, as did the response time. 

We were able to get better performance, by generating more replicas of the services.

System capability: when users = 500 Ramp-up time =10s loop count =10 we received an error % of 0% 

<img width="990" alt="Summary Report-500" src="https://user-images.githubusercontent.com/87549236/157172648-8fcd892a-db40-4440-b3dd-a222117e30fe.png">

when users = 1000 Ramp-up time =10s loop count =10 we received an error % of 38.33%

<img width="990" alt="Summary Report-1000" src="https://user-images.githubusercontent.com/87549236/157172691-206253ae-8852-44ba-b20d-2e90eac4ed83.png">

<img width="990" alt="Graph Results" src="https://user-images.githubusercontent.com/87549236/157172796-3b9eeaa8-e05d-4cd4-a2ef-ecb096b8e65b.png">

As a result, we found that our system can manage a maximum of 750 people. By using two copies, we were able to improve system speed and reduce error percent to 5.04 percent.

<img width="990" alt="Summary Report-1000 - pods2" src="https://user-images.githubusercontent.com/87549236/157172910-8b936aae-c999-4b9a-a68d-7cd5d4022365.png">





