### Azure Function - Add Customer (**mos-registered-user-add-customer-func**)

The **mos-registered-user-add-customer-func** is a service bus triggered Azure function.  

The function picks up user messages from the service bus Service Bus (**sbns-microservices-order-system**) queue **sbq-registered-user-customer**, that were put on by the register function and creates the customer records.

The function saves the customers details to the customer database/table.

&nbsp;  
  
![Add Customer Function](https://github.com/user-attachments/assets/3fb30256-bdbc-4992-90c2-daaf6fcb701e) 

The Add Customer function is based on .NET 8 and uses the MediatR design pattern.

The Github repository is integrated with Azure to provide continuous integration and continuous deployment (CI/CD) to an Azure Function.
  
### Code

The code for **mos-registered-user-add-customer-func** can be found at [code](https://github.com/HammerheadShark666/mos-registered-user-add-customer-func)