It took long time for us to complete the deployment of custos. So we could not properly test it.

Goal: We tried to load test to check when custos setup breaks with different number of users and ramp-up times.

Results:


![WhatsApp Image 2022-05-07 at 12 22 56 AM](https://user-images.githubusercontent.com/87549236/167238198-877257a8-665d-4d51-ba2d-7e7a17b91714.jpeg)

![WhatsApp Image 2022-05-07 at 12 22 52 AM (1)](https://user-images.githubusercontent.com/87549236/167238207-ed6357ee-4a8b-4248-8397-bed2483c2d4a.jpeg)


![WhatsApp Image 2022-05-07 at 12 22 52 AM (2)](https://user-images.githubusercontent.com/87549236/167238210-1d26159f-3dfb-443f-850f-cf0697c2a11f.jpeg)


![WhatsApp Image 2022-05-07 at 12 22 52 AM (3)](https://user-images.githubusercontent.com/87549236/167238212-dbbe22d4-1502-4d54-879f-1779032c5487.jpeg)

![WhatsApp Image 2022-05-07 at 12 22 52 AM (4)](https://user-images.githubusercontent.com/87549236/167238213-d9e592b1-74af-42bf-b0de-bcd1df1c9a03.jpeg)

![WhatsApp Image 2022-05-07 at 12 22 52 AM](https://user-images.githubusercontent.com/87549236/167238216-29c0c24a-c3cc-482e-82ab-a72039a9530c.jpeg)

![WhatsApp Image 2022-05-07 at 12 22 53 AM](https://user-images.githubusercontent.com/87549236/167238231-90167303-d6f5-400d-bfc6-4c1142bd8835.jpeg)

![WhatsApp Image 2022-05-07 at 12 22 53 AM (1)](https://user-images.githubusercontent.com/87549236/167238264-263a4883-149d-4b3d-a45a-fcaa4d4fdc6c.jpeg)

We did load testing  with different number of users and ramp-up times to check if custos setup would break. We tested up to 16 endpoints with 100 concurrent users and 1 seconds ramp up time. While testing we made the following observations. We observed the user service pods are having more failure rate. May be increasing the memory limit of this services would resolve this problem. Most micro-services in custos architecture depend on a single microservice - custos config service which can act as a single point of failure. We can scale up the custos config services or divide the functionalities into multiple microservices so that custos config service does not act as a single point of failure.

Being new using this application, it took more time than we predicted to deploy custos on jetstream. Owing to the delay in deployment, we did not have enough time to implement stress testing and other strategies which we learnt as part of this course. Only drawback which we felt is, if the documentation has been provided with more examples it would have been helpful for users like us who are relatively new to it.

We would like to again thank Team Terra who have been very helpful in completing this assignment successfully. 








