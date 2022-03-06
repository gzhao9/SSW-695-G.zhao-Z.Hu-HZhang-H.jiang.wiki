# Overview
The Calorie Shopping will be a web application on smartphone. Our target users are those who want to gain a healthy diet in life, fitness people, and fat loss people. Users need to register their account through email, and new users need to input their nickname, age, gender, height and weight, and input this information to calculate the body fat rate according to the user's information. Users can choose diets according to their body fat rate: maintain the current body shape, gain muscle and lose fat. Before creating a meal plan, users need to fill in their physical information, such as whether they have allergies to certain foods. All the information of our users, detailed parameters of the food will be stored in a cloud server.
# Technology Stack
## Languages
* JavaScript 
* Python

## Tools
* Pycharm
* VSCode
* Chrome
* Flask
* React

## Infrastructure
* Google Cloud Service

# Solution Design
Calories Shopping will ask new users for their height, weight, age and gender, by using Microsoft E-mail for register, then show them their body fat percentage. After that, the account will link to MySql database. This application's main page is build in React, users can select calculation function, recommendation function, etc. The backend is build by Flask framework, in these components, the information will read and write with MySql database, obtain exercise consumption from external components such as Healthy in IOS.
## High-level Context view
![](https://github.com/gzhao9/SSW-695-G.zhao-Z.Hu-HZhang-H.jiang/blob/main/images/System%20Context%20diagram.png?raw=true)
## Container view
![](https://github.com/gzhao9/SSW-695-G.zhao-Z.Hu-HZhang-H.jiang/blob/main/images/Container%20diagram.png?raw=true)
## Component diagram
![](https://github.com/gzhao9/SSW-695-G.zhao-Z.Hu-HZhang-H.jiang/blob/main/images/Component%20diagram.png?raw=true)
# Non-functional requirements
### Accessibility

1. When people input wrong spelling when searching for food information, the system should correct it.

### Availability

1. The app should be available 24 hours per day and 7 days per week unless the server is under maintenance.

2. If the system breaks down, it should be restarted in 15 seconds.

### Performance

1. While users login, the main page should be shown in 3 seconds.

2. Response time should be less than 3 seconds while the user searches for information about the food.

3. The database of food should store more than 2000 data.

4. The database of users should store more than 5000 users.

### Privacy

1. Users' information should be hidden unless they want to show out.

### Scalability

1. The server should serve at least 1,000 users simultaneously.

### Usability

1. The users should be able to use this application without extra training.

2. 80% of the users will realize this is a meal plan for them within 30 seconds when they first see this application.

### Security

1. Users’ can only find their own information.

2. Ensure users’ account security.