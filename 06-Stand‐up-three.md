# 🛠 Code Implementation

**In the stand up three phase, what we mainly achieved was to deploy the core functionality of the social concept in the high fidelity prototype to the website, and to render the static effect of the recipe website on the other pages.**

**At the same time, we prepared posters, brochures and promotional videos to help us showcase our products during the tradeshow.**


## 🌐 Overview of the Implementation Technology Stack

This project follows the design principle of front-end and back-end separation. Here's a brief overview:

- **🖥 Front End**: Utilizes the React framework.
- **🚀 Back End**: Developed using the Express.js framework.
- **🔗 Communication**: Front-end and back-end communication adopts JSON format.
- **🍪 User Data Preservation**: Cookies are used to store the user name and avatar on the client-side (browser).
- **☁️ Server**: Hosted on an AliCloud server.
- **🌍 Domain**: [http://8.217.79.137/#/app](http://8.217.79.137/#/app)

## 📝 Details of Frontend & Backend

**Front-end part**: 
- Divided into login, registration, home, restaurant, community, chatroom, among other pages.
- All dynamic requests back-end data for dynamic display.

**Back-end part**: 
- Designed using the Express.js framework and RESTful API.
- **Data Storage**: Data is kept in `.json` files within the data folder.
  - `chats.json`: Holds user chats.
  - `events.json`: Contains recent events or gatherings.
  - `forum.json`: Stores community posts.
  - `notification.json`: Keeps user notifications.
  - `users.json`: Retains user details.

## 📚 Website Core Functions Code Explanation - Post and Comment

1. User initiates a post by clicking the post button and inputs the post's title and content.
2. This action prompts the browser to send the “title” and “content” to the server in JSON format.
3. Upon receipt, the server extracts the user's COOKIE to determine the user's identity and then saves the title and content.
4. The COOKIE contains username data, which was written to the browser by the server upon user login.
5. The "Login" function saves the username in the browser via a cookie.

## 💬 Website Core Functions Code Explanation - Real-Time Chat

The system adopts "Polling" to retrieve friend lists, chat history, etc. Here's how it works:

1. It's highly compatible, working seamlessly with most server and client technologies. No special protocols or frameworks are essential.
2. The stateless nature of Polling ensures each request remains independent, greatly simplifying server logic.

**Implementation**:
1. The system sends a request for the friend list every second.

   ![Chat Image 1](https://github.com/UQdeco3500/Hello-World/assets/143379448/9a8b4e50-e58c-4cfa-8a5d-8824c16a8c25.png)
2. When a user selects a friend for a chat (or by default, the first buddy is selected), the system polls to fetch the message list with the current buddy every second.

   ![Chat Image 2](https://github.com/UQdeco3500/Hello-World/assets/143379448/ecba961e-cac0-4cf8-a101-891390e783e5.png)

## Conference Poster and brochures and promotional videos

https://github.com/UQdeco3500/Hello-World/assets/143379448/7ca3f5e2-aff8-487d-9442-7e1c38a730b4


![Brochure](https://github.com/UQdeco3500/Hello-World/assets/143379448/cfa104a1-5276-4fc1-9b76-8a927794d125)

![poster](https://github.com/UQdeco3500/Hello-World/assets/143379448/92910327-fd7c-4d9d-969e-a910c945b585)


