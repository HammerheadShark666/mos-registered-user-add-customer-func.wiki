### Azure Function - Add Customer (**mos-customer-az-function**)

The mos-customer-az-function is a service bus triggered Azure function.  

The function picks up user messages from the service bus queue **sbq-registered-user-customer**, that were put on by the register function and creates the customer records.

The function saves the customers details to the customer db/table.

&nbsp;  
  
![Add Customer Function](https://github.com/user-attachments/assets/3fb30256-bdbc-4992-90c2-daaf6fcb701e)
 
![Register 2](https://github.com/user-attachments/assets/ef293340-43d0-46a4-8570-e640b4425823)

The Add Customer function is based on .NET 8 and uses the MediatR design pattern.

The Github repository is integrated with Azure to provide continuous integration and continuous deployment (CI/CD) to an Azure Function.

The workflow that carries out the CI/CD also executes a Postman collection of tests on the deployed function.



### Code

The code for **mos-customer-az-function** can be found at [code](https://github.com/HammerheadShark666/mos-customer-az-function)