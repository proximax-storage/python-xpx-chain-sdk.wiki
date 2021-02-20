### Transfer Transaction

Transfer transaction is used to send assets between two accounts. It can hold a message of length 1024.
To create Transfer Transaction use **NewTransferTransaction()**.

- Following parameters required:
  - **Recipient** - The address of the recipient account.
  - **Mosaics** - The array of mosaics to be sent.
  - **Message** - The transaction message of 1024 characters.