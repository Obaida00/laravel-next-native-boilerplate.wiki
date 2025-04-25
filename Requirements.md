# Project Requirements
## Project brief
This project aims to provide a set of tools for pharmacists to help them manage their pharmacy, including all their medical products, stock quantities, patients & more.., extending that to offer a patient mohbile application that aims to help patients through their medical treatments, helping to keep track of their drugs and quick direct access to the pharmacist for consultation

---
> _Note:_ requirements are divided based on the MoSCoW prioritization method to 3 main categories:
> * Must-Have features
> * Should-Have features
> * Could-Have features
### Pharmacist Dashboard
---
#### Must-have
* _pharmacist should be able to_ log in to the web dashboard
* _pharmacist should be able to_ view all listed medical products
* search & filter all products
* view a specific product
* edit products, product details (name, image, ...) & product status (available, private, stock)
* remove products
* add/edit stock count for an existing product
* sell products to patients [^1]
    * sell products to mobile app users
    * sell products to non-mobile app users
* a way to respond to the users chats

#### Should-have
* easily view and manage expired/soon-to-expire products
* view patient who use the mobile app
* view a specific patient's order history
* generate reports for all products
* generate reports for all mobile users

#### Could-have
* edit working hours for the day/week
* custom ui themes "light/dark"
* multi-lang support


[^1]: (could be done by a flag like **has mobile account** and providing the account number or username)

---
### Patient Mobile Application
#### Must-have
* _patient should be able to_ log in to the mobile app
* _patient should be able to_ view all pharmacy products
* search & filter all products
* view a specific product
* view his payment history from the pharmacy
* chat and consult the pharmacist
* view if the pharmacist is online or not

#### Should-have
* alarming system, adding reminders to pills and doses
* send image via chat

#### Could-have
* see pharmacy working hours
* custom ui themes "light/dark"
* multi-lang support
