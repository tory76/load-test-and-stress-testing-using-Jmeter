# HTML Reports of Load test 
## Load test (5m)
<img width="1897" height="925" alt="image" src="https://github.com/user-attachments/assets/2fa57c64-293f-461c-b5ee-7cd9d2efbc0b" />
<img width="1796" height="948" alt="image" src="https://github.com/user-attachments/assets/aaae52f4-5161-4ed3-9731-7381050c6f76" />

## Load test (10m)
<img width="1892" height="813" alt="image" src="https://github.com/user-attachments/assets/d4cc701b-b393-4e2f-bdc4-b84f3e28396c" />
<img width="1790" height="935" alt="image" src="https://github.com/user-attachments/assets/2070ef86-5dbb-49e0-8c1c-9f88b066e9b7" />

## Load test (20m)

<img width="1902" height="933" alt="image" src="https://github.com/user-attachments/assets/aa85cc10-ce62-488b-a33b-46e3421e38b5" />
<img width="1693" height="784" alt="image" src="https://github.com/user-attachments/assets/e8ba6782-4b3a-4f06-828e-1a7c75ffe8ba" />



# HTML Reports of Stress test 
## Stress test (850 users)
<img width="1890" height="898" alt="image" src="https://github.com/user-attachments/assets/1ba19b0c-f3f8-4f61-a707-f7f07d973faf" />
<img width="1623" height="865" alt="image" src="https://github.com/user-attachments/assets/5906137d-d5df-445b-9e1a-f0e974418400" />

## Stress test (1050 users)
<img width="1873" height="889" alt="image" src="https://github.com/user-attachments/assets/0752f28c-8814-4b69-a58c-188cb8138459" />
<img width="1648" height="394" alt="image" src="https://github.com/user-attachments/assets/420f2db3-7dcc-4f3f-b526-fea26ef3fa56" />

## Stress test (1500 users)
<img width="1845" height="849" alt="image" src="https://github.com/user-attachments/assets/e6b8278a-58b3-4bec-9ce7-a3b95bf5b73f" />
<img width="1599" height="546" alt="image" src="https://github.com/user-attachments/assets/ee6e42d8-96a8-4b73-83a7-9b1433a590b2" />
<img width="1581" height="819" alt="image" src="https://github.com/user-attachments/assets/82531efe-5f13-4450-b1ec-79138d815b38" />

# SS of excel file

## Load Test
<img width="984" height="681" alt="image" src="https://github.com/user-attachments/assets/c60b5d1a-a344-4917-b09e-8ab268ec62ae" />
<img width="1903" height="683" alt="image" src="https://github.com/user-attachments/assets/4fbc3c0d-aeba-44b0-ad32-8700f4484b48" />
<img width="1724" height="620" alt="image" src="https://github.com/user-attachments/assets/582e9bc6-80c2-405e-98d7-764ae9f86b6e" />
<img width="1393" height="419" alt="image" src="https://github.com/user-attachments/assets/2ac2d466-331c-4958-b345-f0e637556761" />

### Load test is not successful as actual throughput ≠ expected throughput

## Stress test
<img width="1863" height="608" alt="image" src="https://github.com/user-attachments/assets/2ebd0db6-5c29-492b-8353-3f6617623cca" />
<img width="1877" height="663" alt="image" src="https://github.com/user-attachments/assets/1e2372a4-b3cf-4441-b620-c5654ad3c6ee" />

 # Booking API Performance Testing Using JMeter
 ## Project Overview

This project contains performance testing for the Booking API using Apache JMeter.
Both Load Testing and Stress Testing were performed to analyze the system’s behavior under different traffic volumes.

### Tools & Technologies

1.Apache JMeter 5.6+

2.Java JDK 8+

3.Git & GitHub

4.Microsoft Excel / LibreOffice

### Prerequisites
Tool          | Version     
------------- | ----------- 
Java JDK      | 8 or higher 
Apache JMeter | 5.6+        
Git           | Latest      

### How to Run the Test
### Step-1: Open Test Plan
jmeter

Open the file:
booking.jmx

Step-2: Run Load Test
jmeter -n -t booking.jmx -l loadtest.jtl -e -o LoadReport

### Take screenshots of:

1.Request Summary

2.Statistics Table

3.Load Test Excel Sheet

Then delete:

### Step-3: Run Stress Test
jmeter -n -t booking.jmx -l stresstest.jtl -e -o StressReport

dmoney.jtl
HTMLReport/


### This performance testing identifies system stability, bottlenecks, and breaking points of the Booking API.
### The reports provide insight into response times, throughput, and error rates under increasing loads.



