This page contains a proposal for the design of the system.

In essence, the application functions as a small webshop. Users place an 'order' of wanting to send an opt-out letter. Users then pay. Finally, we make sure letters that have been paid for are sent.

In our design, we consider the following principles:
* **Reliable:** We have to ensure that any order that has been paid for is also sent
* **Abuse:** We have to limit the possibility of [abuse](https://github.com/marc-smits/OptMeOut/wiki/Design#abuse)
* **Zero-knowledge:** There is a wish for the application to be zero knowledge. That is not storing any information on users on our end. 

The last requirement is difficult to combine with the two above. Not storing any information at all makes it difficult to ensure that for everyone who has paid, a letter is sent and that the system cannot be abused. The design will therefore focus on limiting the amount of data stored as much as possible. It will also limit the amount of time it needs to store this data as much as possible.


The design focuses on the interactions between the different components of the system (client, server, payment provider and postal provider). We will show these interactions with UML sequence diagrams.

# Sequence Diagrams

## User Interaction

This diagram shows the interactions that happen when a user visits the site, places an order and pays. The Server will request a payment link from the Payment Provider and store any verified payments into the queue so that these can be fulfilled.

![sequence_user_interaction](https://github.com/user-attachments/assets/bbe43d5d-dbd6-4c42-b4af-40f96113f837)

## Loop

This diagram shows the interactions between the Server and the postal provider that need to happen periodically to send the letters. This could be implemented with e.g. a cron job. It will clear out the queue that has been built up during the user interactions above. Any personal data that has been stored will be removed the moment the letter has been handed over to the postal provider.

![sequence_loop](https://github.com/user-attachments/assets/81ed8354-db01-4ef6-9bfb-1c1122c5fe51)

## Abuse
We identify the following ways of potential abuse:
1. Users sending their own PDF for €0.01 to any address

This risk will be mitigated by generating the PDF on the server, where it will be stored temporarily. 

2. Users sending a large amount of letters for €0.01, raising costs

This risk will be mitigated by blocking a second letter that has a €0,01 payment
- After a €0,01 payment has been made;
- we use the identifier from the account-holder;
- hash this identifier (to ensure anonimity of the account-holder);
- check the hash against hashes that we have stored ;
- if found: inform the user that their letter has not been send and why.
- if not: store the new hash

# Implications
The implications of the design on our aforementioned principles:
* **Reliable:** This is ensured. Since the orders are stored in a database until they are fulfilled, we can ensure they will get sent even when, for example, the postal provider is down for maintenance.
* **Abuse:** We have to limit the possibility of abuse (e.g. someone using the service to send their own PDFs for cheap). When a user places an order, the recipient address is checked against a list of possible addresses, ensuring the letter cannot be sent elsewhere. The PDF is generated on the server when fulfilling the orders, also ensuring it is not possible to send other letters than the one intended.
* **Zero-knowledge:** As mentioned, this is difficult to combine with the above two. The system is therefore not fully zero-knowledge. However, up to a verified payment is received from the payment provider, no personal details are stored at all. Once a verified payment has been received, only the details needed to generate the letter are stored. These are removed once the letter has been sent. Ensuring we store the least amount of data for the least amount of time possible. This seems like a good trade-off because any of the data we are storing temporarily will also be stored (at the very least temporarily) by third parties we use, such as the payment and postal provider.